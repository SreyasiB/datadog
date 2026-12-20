# Pod Restart Automation

Monitor-triggered Datadog automation that identifies running pods associated with database connection errors, evaluates CPU usage, and conditionally dispatches a GitHub Actions workflow to restart selected pods.

## Execution Flow

1. **Start from a monitor trigger.**
   - Begin metric collection.
   - Independently post an initial Slack message and store its timestamp for threaded updates.

2. **Identify affected pods.**
   - Query the database connection error metric over the preceding hour.
   - Extract pod names from returned metric groups.
   - Query running pod status over the preceding 10 minutes.
   - Intersect the two lists to retain affected pods that are still running.

3. **Apply the affected-pod count check.**
   - If the number of affected running pods is at most four, evaluate CPU usage.
   - If it is greater than four, send a manual-investigation notification.

4. **Evaluate CPU usage.**
   - Query CPU usage and CPU limits over the preceding hour.
   - Calculate CPU usage as a percentage of the limit.
   - Sort pods by CPU percentage and select up to four.
   - If any evaluated pod exceeds 95%, dispatch GitHub Actions with the selected pod names.
   - Otherwise, notify engineers to investigate or consult the runbook.

5. **Dispatch the restart workflow.**
   - Invoke `restart-pod.yml` using the production parameters above.
   - Pass selected pod names as a comma-separated string.
   - On action failure, retry once after 60 seconds.
   - If the action still fails, send manual recovery instructions to Slack.

6. **Check deployment replicas.**
   - Wait 10 minutes after a successful dispatch action.
   - Compare the latest desired and ready replica values.
   - Post a success-style notification if they match, or an attention notification if they differ.
   - Continue to monitor-status polling in either case.

7. **Poll for monitor recovery.**
   - Wait 15 minutes before each status check.
   - Stop when the source monitor's overall state becomes `OK`, or after 10 checks.
   - Send a final recovered or unresolved notification.

## Metrics and Calculations

### Database connection errors

Lookback: **1 hour**  
Scalar aggregation: **last**

```text
sum:gcp.logging.user.database_connection_errors{*} by {pod_name}.as_count()
```

Affected pod names are extracted from the returned groups. The JavaScript does not explicitly filter groups by a positive error count.

### Running pod status

Lookback: **10 minutes**  
Scalar aggregation: **last**

```text
avg:kubernetes_state.pod.status_phase{project_id:demo-prod-us,kube_deployment:demo-deployment,pod_phase:running,kube_app_instance:demo-app} by {pod_name}
```

Only groups with a returned value greater than zero are treated as running.

### CPU percentage

Lookback: **1 hour**

```text
CPU usage:
sum:container.cpu.usage{(<affected-running-pod-filter>) AND container_name:demo-container} by {pod_name}

CPU limit:
sum:container.cpu.limit{(<affected-running-pod-filter>) AND container_name:demo-container} by {pod_name}

CPU percentage:
100 * (cpu_usage_nanocores / cpu_limit_nanocores)
```

The usage query uses the maximum value over the window. The limit query uses the latest value. This is not an instantaneous CPU percentage.

### Replica comparison

```text
Desired replicas — latest value over 30 minutes:
sum:kubernetes_state.deployment.replicas_desired{kube_cluster_name:demo-prod-us,kube_namespace:demo-us,kube_deployment:demo-deployment}

Ready replicas — latest value over 10 minutes:
sum:kubernetes_state.deployment.replicas_ready{kube_cluster_name:demo-prod-us,kube_namespace:demo-us,kube_deployment:demo-deployment}
```

## GitHub Actions Inputs

The active production dispatch passes:

```json
{
  "GKE_CLUSTER": "demo-prod-us",
  "GKE_REGION": "us-central1",
  "NAMESPACE": "demo-us",
  "POD_NAME": "<comma-separated-selected-pod-names>",
  "PROJECT_ID": "demo-prod-us",
  "PROJECT_NUMBER": "12345678"
}
```

## Manual Recovery

If the GitHub dispatch fails, the workflow sends instructions equivalent to:

```bash
gcloud container clusters get-credentials demo-prod-us \
  --region us-central1 \
  --project demo-prod-us

# Replace the placeholders with verified target pod names.
kubectl delete pod <pod-name-1> <pod-name-2> -n demo-us

kubectl get pods -n demo-us
kubectl get deployment demo-deployment -n demo-us
```

> Deleting pods is disruptive. Verify the cluster context, target names, available capacity, and applicable operational procedures before running these commands.

## Timing

| Operation | Configured duration |
|---|---|
| GitHub dispatch retry delay | 60 seconds; one retry |
| Wait before replica comparison | 10 minutes |
| Monitor polling interval | 15 minutes |
| Maximum monitor checks | 10 |
| Maximum polling sleep time | 150 minutes |

The restart path includes approximately **160 minutes of configured waits**, excluding action execution and retry time.

## Important Limitations and Review Items

### Restart selection is not restricted to pods above 95%

A restart is allowed when **any** evaluated pod exceeds 95%. The dispatched list contains up to four highest-CPU pods, including selected pods that may be below 95%.

