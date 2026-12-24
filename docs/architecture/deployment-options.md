# Deployment Options

Policy Forge is intended for regulated cloud operating models, including environments with stricter isolation requirements.

You run it in your own environment; it is not a hosted service. Public deployment descriptions stay conceptual:

- Deployment in your own cloud account
- Deployment on your own servers with Docker
- Restricted network deployment
- Air-gapped readiness path

Supported container platforms are AWS ECS Fargate (including AWS GovCloud), Azure Container Apps, Google Cloud Run, and Docker. Kubernetes deployment (Helm charts and manifests) is no longer offered.

This repository does not include deployment internals or live infrastructure values.
