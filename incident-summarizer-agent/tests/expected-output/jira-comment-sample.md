_Below information is AI generated with the source as the incident slack thread_.

**What happened**: 
- Trigger: Page "Test monitor" (DD INC XXXX, Jira INC-XXXX, SEV-4/P4). Region: US. Service: demo-service-prod-us.
- ~10:35–10:37 AM PST on 12/12/26, demo-api logged Pub/Sub NOT_FOUND (Resource not found) errors publishing to topics demo_events_produs and demo_events_out_us.
- Initial checks: no errors in the 15 min after the page. Pods were up with no restarts. Someone asked whether the ongoing 3.5.0 production deployment (12/7–12/16) was related.
- Escalated to service on-call and a platform primary. A Teams bridge was held. The page was manually resolved on SME guidance and the call concluded.
- Logs showed all alert logs came from one user-create event, with an initial publish failure plus 3 retries on each of the 2 topics. Successful publishes continued before, during and after the window.
- External support: GCP support case XXXXXX opened by NOC.
  - GCP found both topics exist in prod, with no deletions. The app's publish requests were sent to the dev project instead, where the topics don't exist, hence NOT_FOUND.
  - GCP raised no platform fault. It lowered the case from P1 to P2 after waiting >3h for a customer response.
- Root cause (supported by GCP's timeline and team analysis):
  - The app resolves its project ID in PubSubServiceImpl.kt via ServiceOptions.getDefaultProjectId() ?: "dev-us".
  - The Helm charts set none of GOOGLE_CLOUD_PROJECT, GCLOUD_PROJECT or GOOGLE_APPLICATION_CREDENTIALS. Project lookup therefore depends on the GKE metadata server call, which returns null silently if the call fails.
  - A routine GKE system update restarted gke-metadata-server on the node at 18:36:19 UTC (10:36 AM PST). The restart lasted ~1.8s and ended 18:36:20.856 UTC.
  - During that window one publish (8 requests: initial + 3 retries on each of 2 topics) fell back to the dev project and failed. The same pod published successfully to prod at 18:36:29 UTC.
  - GCP reported zero NOT_FOUND errors for prod across 12/12–12/14/26.

**Impact**: 
- Exactly 1 user affected, from a single user-create event.
- 8 failed publish requests in total (initial + 3 retries on each of 2 topics) in a window of ~1.8s.
- No wider customer impact or ongoing errors reported. Publishing succeeded before, during and after the window.
- Severity assessed as SEV-4/P4.

**Mitigation**:
- The affected user's profile was remediated. 
- The page was manually resolved on SME guidance. Pub/Sub publishing self-recovered once the metadata server restart completed (~1.8s). No rollback or restart was needed.
- Permanent fix proposed: Google suggested a fix, shared as a screenshot whose contents are not readable in the thread. The team is considering adding the project-ID environment variable to the deployment. This has not been confirmed as done.
- Current state: Resolved.
