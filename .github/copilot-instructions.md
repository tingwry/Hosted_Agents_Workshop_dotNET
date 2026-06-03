# Copilot Instructions — Hosted Agents Workshop

## Language
This repository targets **.NET 10** and builds **Microsoft Foundry Hosted Agents**.
Agents expose an HTTP `POST /responses` endpoint and authenticate to Foundry using `DefaultAzureCredential`.

## Code style
- Prefer **deterministic local tools** for domain logic rather than delegating reasoning to the model.
- Keep classes **small, single-purpose, and testable**; inject dependencies rather than constructing them inline.
- Avoid hidden state in tools so their behaviour is reproducible.

## Testing
- Suggest **xUnit** coverage for every change to a deterministic tool.
- Each new or modified tool method should ship with at least one unit test for core behaviour and one for an edge case.

## Response style
Keep answers concise and operational — short, actionable guidance over long explanations.