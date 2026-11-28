# Sapiom Agent Payment Mental Model

This repository folder is an independent educational artifact for Day 5 of a 17-day AI Developer Experience challenge. It explains the developer mental model behind letting an AI agent make a purchase with [Sapiom](https://docs.sapiom.ai/), based on Sapiom’s official documentation. The goal is to help developers understand the roles, keys, purchase flow, and `nextAction` control flow before building an integration.

## What this artifact covers

- The roles in the workflow: Platform/Backend, Agent, Payment code, plus User, Merchant, and Sapiom as described in the docs.
- Which key each role uses (Platform key, User key) and the documented responsibilities.
- What happens during a purchase: request, check, pay, completed/confirm, and cancellation cautions.
- What `nextAction` means and how agents should handle it.
- Pre-integration checklist and implementation questions.
- Fact-check summary, claims requiring verification, and suggested improvements.

## Main file

- **Guide:** [`day-05-sapiom-agent-payment-mental-model.md`](./day-05-sapiom-agent-payment-mental-model.md)

## How to use this guide

1. Read the guide start to finish for the mental model.
2. Use the **Keys and responsibilities** table to map your backend, agent runtime, and browser/payment code.
3. Use the **Before you build** checklist before implementing.
4. Verify any uncertain details against the official Sapiom docs, especially transaction/API reference pages for complete `nextAction` behavior.

## Sources (official Sapiom documentation)

- [Agent purchases with Sapiom](https://docs.sapiom.ai/)
- [How an agent pays](https://docs.sapiom.ai/how-an-agent-pays)
- [First purchase](https://docs.sapiom.ai/first-purchase)
- [Sapiom API overview](https://docs.sapiom.ai/api-reference/overview)

## Scope and accuracy notes

- This is an **educational walkthrough**, not a production payment implementation.
- It does **not** claim a real purchase was made.
- It includes only facts supported by the official documentation reviewed; uncertain details are labeled as requiring verification.
- No secrets or real API keys are included.

## Author

**Qasim Rokeeb**

- GitHub: [https://github.com/Qasim-Rokeeb](https://github.com/Qasim-Rokeeb)
- LinkedIn: [https://linkedin.com/in/qasim-rokeeb](https://linkedin.com/in/qasim-rokeeb)
- Portfolio: [https://qasimrokeebdevrel.vercel.app/](https://qasimrokeebdevrel.vercel.app/)
