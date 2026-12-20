# Datadog Incident Thread Summarizer (Slack → Jira)

An event-driven incident documentation pipeline built on **Datadog Workflow Automation**, **Bits Agent Builder**, and a versioned **Datadog Skills Library** skill. It reads unstructured Slack incident threads, redacts sensitive data, extracts verified facts into a strict JSON schema, formats the output for Jira, and posts clean incident updates without overwriting manual responder edits.

---

## Why This Design?

During live incidents, Slack threads are messy—root causes shift, hypotheses get debated, logs get pasted, and sensitive values (tokens, customer IDs, IPs) occasionally surface. Pure autonomous agents introduce unnecessary blast radius and unpredictable writes.

This project uses a **hybrid deterministic + LLM architecture**:
- **Deterministic orchestration** handles triggers, Slack thread fetching, Jira key linking, formatting, and Jira API writes.
- **Read-only AI extraction** (`Run Agent` with zero write tools) handles only unstructured text synthesis into a strict JSON Output Schema.
- **Defense-in-depth redaction** combines prompt-level masking rules (`SKILL.md`) with pre-agent regex scrubbing before sensitive strings enter model context.

---

## Architecture

```mermaid
sequenceDiagram
    actor Eng as On-Call Engineer
    participant Slack as Slack Incident Thread
    participant DD as Datadog Workflow Automation
    participant Agent as Bits Agent (Read-Only + Skill)
    participant Jira as Jira Ticket

    Eng->>Slack: Trigger update (slash command / resolve event)
    Slack->>DD: Send channel_id, thread_ts, jira_key
    DD->>Slack: Fetch thread replies (conversations.replies)
    Slack-->>DD: Raw thread messages
    DD->>DD: Pre-redact obvious secrets/PII (JS Function)
    DD->>Agent: Run Agent with /incident-thread-extractor + JSON Output Schema
    Agent-->>DD: Strict JSON (status, what_happened, impact, mitigation, open_questions)
    DD->>DD: Unescape \n & normalize Jira markup (format-jira-comment.js)
    DD->>Jira: Append timestamped summary comment
    DD->>Slack: Post confirmation link in thread
```

---

## Key Features & SRE Guardrails

- **Zero Write Blast Radius:** The Bits Agent has no Jira/Slack write permissions; all mutations happen in explicit, auditable Workflow Automation steps.
- **Mandatory Data Masking:** Redacts API keys, JWTs, webhook URLs, customer/tenant IDs, emails, phone numbers, IPs, and query parameters using standardized placeholders (`[REDACTED_SECRET]`, `[REDACTED_CUSTOMER_ID]`, `[REDACTED_IP]`, `[REDACTED_EMAIL]`).
- **Zero-Fabrication Fallbacks:** Missing or unconfirmed fields explicitly output `"Not yet confirmed in thread."` instead of guessing metrics, timestamps, or root causes.
- **Clean Jira Formatting:** A post-processing JavaScript Function step unescapes literal `\n` characters and converts Markdown bullets/bolding into clean Jira-ready markup.
- **Non-Destructive Updates:** Posts structured comments (or targets a dedicated field) rather than clobbering the Jira `Description` edited by humans.

---

## Quick Start Setup

### Step 1: Create the Skill in Datadog Skills Library
1. Navigate to **Bits AI > Skills Library** in Datadog and click **Create Skill**.
2. Set the **Name** to `Incident Thread Extractor` and **Skill ID** to `incident-thread-extractor` (this becomes the `/incident-thread-extractor` slash command).
3. Set **Visibility** to **Shared**, paste the instructions below, and click **Save**:

```markdown
# Incident Thread Extractor

## Role & Goal
You are an incident documentation specialist. Read the provided Slack incident thread messages in chronological order and extract verified facts into structured incident fields for Jira documentation, strictly redacting all sensitive data before output.

## Extraction Rules
1. **What Happened (`what_happened`):** Summarize the trigger, root cause (if confirmed), affected service(s), and key timeline milestones. Distinguish between confirmed causes and active hypotheses.
2. **Impact (`impact`):** Extract user-facing symptoms, affected customer segments, error rates, latency spikes, or degraded endpoints. Include specific numbers or timestamps mentioned in the thread.
3. **Mitigation (`mitigation`):** List concrete actions taken to contain or resolve the incident (e.g., rollbacks, feature flag toggles, scaling, traffic rerouting, hotfixes) and the current recovery state.
4. **Open Questions / Unconfirmed Claims (`open_questions`):** Capture unresolved questions, suspected-but-unverified causes, or pending follow-up checks.

## Sensitive Data Masking & Redaction Rules (Mandatory)
Before generating any output field, scan all extracted facts and replace sensitive values with standardized placeholders. **Never** include raw sensitive values anywhere in your response—even inside quotes, stack traces, URLs, or examples:

- **Secrets & Credentials:** Replace API keys, tokens, passwords, private keys, JWTs, webhook URLs, and connection strings with `[REDACTED_SECRET]`.
- **Personal Identifiable Information (PII):**
  - Email addresses -> `[REDACTED_EMAIL]`
  - Phone numbers -> `[REDACTED_PHONE]`
  - End-user full names, physical addresses, or government/tax IDs -> `[REDACTED_PII]`
  - *Exception:* Internal engineer first names or Slack handles referenced as incident responders (e.g., `@oncall-eng`) may remain if needed to clarify who executed a mitigation step.
- **Customer & Account Identifiers:** Replace specific customer names, tenant IDs, account IDs, user IDs, or order/transaction IDs with `[REDACTED_CUSTOMER_ID]`. Aggregate counts are allowed (e.g., `"impacted ~45 enterprise tenants"` instead of listing tenant IDs).
- **Network & Infrastructure Secrets:** Replace private/customer IP addresses with `[REDACTED_IP]`, and strip sensitive query parameters from URLs (keep only the base path, e.g., `https://api.example.com/v1/checkout?[REDACTED_PARAMS]`).
- **Financial & Payment Data:** Replace credit card numbers, bank account numbers, routing numbers, or billing details with `[REDACTED_FINANCIAL]`.

### Masking Examples
- *Raw Slack message:* `"Customer AcmeCorp (tenant_id: tnt_98a7bc) failing on /v1/pay?token=sk_live_9921a from IP 10.24.18.92, user john.doe@acmecorp.com"`
- *Redacted Jira output:* `"Customer [REDACTED_CUSTOMER_ID] failing on /v1/pay?[REDACTED_PARAMS] from IP [REDACTED_IP] (reported by [REDACTED_EMAIL])."`

## Strict Guardrails
- **Zero fabrication:** Rely strictly on statements present in the Slack thread (and linked Datadog alert context, if explicitly provided). Never guess missing metrics, timestamps, or root causes.
- **Explicit fallback:** If a category has no confirmed information in the thread yet, output `"Not yet confirmed in thread."`
- **Signal over noise:** Ignore casual chatter, `+1` reactions, or duplicate status pings unless they confirm a state change (e.g., "metrics back to normal").
- **Concise engineering tone:** Write in clear, scannable bullet points or short factual sentences suitable for a Jira ticket.
```

---

### Step 2: Build the Agent in Bits Agent Builder
1. Go to **Actions > Bits Agent Builder** (or **Bits AI > Agents**) and click **New Agent > Start from scratch**.
2. Name the agent `Jira Incident Summarizer`.
3. In **Instructions**, enter:
   > Always follow the `/incident-thread-extractor` skill instructions when analyzing incident threads. Do not execute write actions or modify external systems; return only the structured extraction.
4. Under **Skills**, click **+** and attach **Incident Thread Extractor** (`incident-thread-extractor`). Keep the **Datadog MCP Server** enabled.
5. Leave all **write/mutation tools disabled** (read-only only).

---

### Step 3: Build the Datadog Workflow

1. **Trigger:** Configure a Slack shortcut/slash command or Datadog Incident trigger passing `channel_id`, `thread_ts`, and `jira_key`.
2. **Fetch Thread:** Add a Slack action (or HTTP step calling `https://slack.com/api/conversations.replies`) to retrieve the thread messages.
3. **Run Agent:** Add a **`Run Agent`** step referencing `Jira Incident Summarizer`. In **Run Instructions**, pass:
   ```text
   Use /incident-thread-extractor to summarize the following Slack incident thread for Jira ticket {{ Steps.Extract_Jira_Key.jira_key }}:
   {{ Steps.Get_Slack_Thread.messages }}
   ```
   Paste this JSON into **Output Schema**:

```json
{
  "type": "object",
  "properties": {
    "incident_status": {
      "type": "string",
      "enum": ["investigating", "identified", "mitigated", "resolved", "unknown"],
      "description": "Current operational status derived strictly from the latest confirmed messages in the thread."
    },
    "what_happened": {
      "type": "string",
      "description": "Concise bullet points summarizing trigger, confirmed root cause, affected services, and key timeline events."
    },
    "impact": {
      "type": "string",
      "description": "Concise bullet points detailing customer/system impact, error rates, or latency. Output 'Not yet confirmed in thread.' if absent."
    },
    "mitigation": {
      "type": "string",
      "description": "Concise bullet points of actions taken to mitigate or resolve the issue. Output 'Not yet confirmed in thread.' if absent."
    },
    "open_questions": {
      "type": "string",
      "description": "Unresolved questions, unverified hypotheses, or pending follow-ups. Output 'None.' if none exist."
    }
  },
  "required": [
    "incident_status",
    "what_happened",
    "impact",
    "mitigation",
    "open_questions"
  ],
  "additionalProperties": false
}
```

4. **Format Output for Jira:** Add a **Function** step after `Run Agent` to unescape literal `\n` characters and normalize Markdown into clean Jira markup:

```javascript
const res = $.Steps.Run_Agent?.finalResponse || {};

function cleanField(val) {
  if (!val) return "Not yet confirmed in thread.";
  return String(val)
    // Convert literal "\n" sequences into real newlines
    .replace(/\\n/g, "\n")
    // Normalize "\r\n" to "\n"
    .replace(/\r\n/g, "\n")
    // Convert Markdown bold (**text**) to Jira wiki bold (*text*)
    .replace(/\*\*(.*?)\*\*/g, "*$1*")
    // Convert leading "- " or "* " bullets cleanly
    .replace(/^\s*[-*]\s+/gm, "• ")
    .trim();
}

const status = cleanField(res.incident_status).toUpperCase();
const whatHappened = cleanField(res.what_happened);
const impact = cleanField(res.impact);
const mitigation = cleanField(res.mitigation);
const openQuestions = cleanField(res.open_questions);

const formattedComment = [
  `*Incident Update (Status: ${status})*`,
  "",
  "*What Happened*",
  whatHappened,
  "",
  "*Impact*",
  impact,
  "",
  "*Mitigation*",
  mitigation,
  "",
  "*Open Questions / Unconfirmed*",
  openQuestions
].join("\n");

return {
  formatted_comment: formattedComment
};
```

5. **Update Jira & Confirm:** Add a **Jira `Add comment`** step using `{{ Steps.Function.formatted_comment }}`, followed by an optional **Slack `Send message`** (in-thread) confirmation link.

---

## Trade-offs & Known Limitations

- **LLMs are not a sole DLP control:** Prompt-level masking in `SKILL.md` reduces accidental leaks, but high-compliance environments should also add a deterministic pre-agent regex scrubber before LLM inference and restrict Slack secret sharing at the source.
- **Jira Cloud vs. Data Center formatting:** The Function step outputs Jira wiki-friendly markup (`*bold*`, `• ` bullets). If using Jira Cloud REST API v3 directly with rich text, emit Atlassian Document Format (ADF) JSON instead.
- **Slack pagination & permissions:** The Datadog Slack integration must be invited to private incident channels (`/invite @Datadog`) and have history-read scopes; long incident threads (>100 messages) require pagination on `conversations.replies`.
- **Single-point linkage:** The workflow assumes the Jira key is passed in the trigger or extractable from the parent Slack message rather than asking the agent to guess which ticket to update.

---

## Security & License

All fixtures and examples in this repository use **synthetic data only**—no real customer identifiers, internal URLs, or credentials are included.

Licensed under the [MIT License](LICENSE).