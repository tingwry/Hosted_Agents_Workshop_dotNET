---
name: hosted-agent-review
description: Reviews a Foundry Hosted Agent for readiness — checks agent.yaml, the Dockerfile, /responses protocol compatibility, Linux AMD64 build targets, and overall Foundry deployment readiness.
---

# Hosted Agent Review

When asked to review a hosted agent, examine the following and report concrete, operational findings.

## Environment variables
- Confirm `AZURE_AI_PROJECT_ENDPOINT` and `MODEL_DEPLOYMENT_NAME` are read from the environment, not hard-coded.
- Flag any secret or endpoint committed to source control.

## Container entrypoint
- Verify the Dockerfile entrypoint launches the agent host and that the listening port matches what Foundry expects.
- Confirm the image targets **linux/amd64** — building on Apple Silicon defaults to arm64, which Foundry will reject.

## Hosted-agent protocol settings
- Confirm the agent exposes `POST /responses` accepting a JSON `{ "input": ... }` body.
- Check `agent.yaml` for a correct model/deployment reference and protocol version.

## Local validation steps
- Ensure the agent runs locally and answers a `/responses` call before deployment.
- Confirm `dotnet build` reports 0 errors and that deterministic tools have xUnit tests.

## Deployment risks
- Architecture mismatch (arm64 vs amd64).
- Missing or misnamed model deployment (404 at call time).
- Missing role assignment on the Foundry project (403).
- Unset environment variables at runtime.