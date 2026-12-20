# Datadog

This repository serves as the central repository for all related projects utilizing Datadog for monitoring and observability.

## Projects in brief

1.  [gcp-cloudrun-bigtable-observability](https://github.com/SreyasiB/datadog/tree/main/gcp-cloudrun-bigtable-observability): This project demonstrates an observability setup (a sample dashboard with few alerting strategies) for monitoring a containerized application deployed on **Google Cloud Run** with **Google Cloud Bigtable** as the backend datastore.
2.  [incident-summarizer-agent](https://github.com/SreyasiB/datadog/tree/main/incident-summarizer-agent): This project automates incident documentation by turning unstructured slack incident threads into clean, structured Jira ticket updates using **Datadog Workflow Automation** and **Bits Agent Builder** reducing post-incident **documentation toil by ~85%**. 
3.  [auto-remediate-by-pod-restarts](https://github.com/SreyasiB/datadog/tree/main/auto-remediate-by-pod-restarts): This project automates remediation of recurring Alerting Monitor using **Datadog Workflow Automation** by identifying running pods associated with database connection errors, evaluates CPU usage, and conditionally dispatching a **GitHub Actions workflow** to restart selected pods eliminating **15+ monthly on-call escalations** and saving **~4 engineering hours/month**

