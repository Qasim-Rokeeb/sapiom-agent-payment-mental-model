# How an AI agent makes a purchase with Sapiom

## Who this guide is for

This guide is for developers building a platform where an AI agent can make purchases on behalf of users. It explains the core Sapiom workflow, the responsibilities of each part of the integration, and the key concepts to understand before implementation.

This is an educational mental model based on Sapiom's official documentation. It is **not** a production payment implementation guide.

## The mental model

Sapiom is described as payment infrastructure for platforms whose agents shop for many users. Each user has their own Sapiom user key and saved cards.

The documentation describes three parts of your product that work together on every purchase, and also describes the broader parties involved in the flow. For this guide, the roles map as follows:

- **Platform (You / your backend)**: Creates a Sapiom user and a user key for each of your users, and keeps keys on your backend. The backend holds your platform key and a user key for each user, and gives the agent one user's key per session.
- **Backend**: The backend part of your platform. It uses the platform key to create Sapiom users and keys, and it provides the agent with one user's key per session.
- **Agent**: Buys for one user at a time, with that user's key. It asks to buy, follows `nextAction`, and sends the user any link they need to act on.
- **Payment code**: Runs beside the agent's browser. It holds the same user key as the agent for that session, attaches Sapiom Browser Pay, fills in the placeholder card, and submits checkout.

Other parties named in the documentation:

- **The user**: Adds a card and sets a budget on pages that show your brand.
- **The merchant**: Sets the prices and the total, and owns the order.
- **Sapiom**: Keeps each user's cards, checks each purchase, and sends the real card to checkout.

> **Note:** The prompt for this guide asked for Platform, Backend, Agent, and Payment code as roles. Sapiom's "How an agent pays" page describes Backend, Agent, and Payment code as the three parts that hold keys and do work in the purchase flow. "Platform/You" is described separately in the overview. I kept them explicit to avoid inventing a different model.

## Keys and responsibilities

| Role | Key | Responsibility |
|---|---|---|
| Platform / Backend | Platform key | Create Sapiom users and user keys; keep keys on your backend; register webhook receiver (per API overview). Keep it in your backend. |
| Platform / Backend | User key (per user) | Stored/managed by backend; give the agent one user's key per session. |
| Agent | One user's key | Buy for one user at a time; ask to buy; follow `nextAction`; send the user any link they need to act on. Use the user's key for every call made on that user's behalf. |
| Payment code | The same user key | Run beside the agent's browser; attach Sapiom Browser Pay; fill in the placeholder card; submit checkout. Read the placeholder itself at `payment_ready` rather than putting it in the agent's prompt or logs. |

**Documentation guardrails reflected in this table:**

- Never use one user's key for another user.
- Never give the agent the platform key.
- Keys are sent in an `x-api-key` header (REST API and MCP tools).
- Keys starting with `sk_test_` reach the sandbox, a separate environment with its own users and cards.

## What happens during a purchase

The documentation describes a high-level flow and a more detailed purchase sequence. The steps below combine those documented facts.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Backend
    participant A as Agent
    participant S as Sapiom
    participant P as Payment code
    participant M as Merchant

    Note over U,S: Setup: user adds card and budget on a Sapiom-hosted page
    B->>A: Provide one user's key for the session
    A->>S: Create purchase with merchant, items, and total
    S-->>A: transactionId and nextAction
    S->>S: Check budget and spending limits
    loop Until payment_ready or a terminal state
        A->>S: Follow nextAction on the same transaction
        S-->>A: Updated transaction state and nextAction
        alt Human action required
            A->>U: Send action link to the actor named by nextAction
            U->>S: Complete action on hosted page
            S-->>A: Updated transaction state
        end
    end
    A->>P: Run payment code at payment_ready
    P->>S: Read placeholder and use Browser Pay
    P->>M: Submit merchant checkout with placeholder
    Note over S,M: Browser Pay swaps in the real card for the payment processor
    S-->>A: Transaction status is completed
    A->>M: Confirm order with merchant
    A->>U: Report outcome
```

### Numbered flow

1. **Setup (before or as needed)**  
   - **Backend/platform does:** Creates a Sapiom user and user key for each user. Keeps platform and user keys on the backend. Gives the agent one user's key per session.  
   - **User does:** Adds a card and sets a budget for the next 30 days on pages that show your brand. Card details are entered only on Sapiom's hosted pages.  
   - **Sapiom does:** Keeps each user's cards, checks purchases, and executes/sends card data according to its flow.

2. **Request**  
   - **Agent does:** Sends what it's buying (merchant, items, and total) with the user's key. Creates the purchase with MCP tools or the REST API.  
   - **Sapiom does:** Returns a transaction response, including a `transactionId` in the documented flow.

3. **Check**  
   - **Sapiom does:** Checks the purchase against the user's budget and your spending limits. Without a budget, the user enters their security code on a hosted page.  
   - **Agent does:** Follows `nextAction` until the purchase is `payment_ready`. Sends the user any link they need to act on.  
   - **User may need to do:** Complete an action on a Sapiom-hosted page when `nextAction` requires it (for example, entering security code when there is no budget, as described in the docs). Action links are secrets; send each one only to the person `nextAction.actor` names.

4. **Pay**  
   - **Payment code does:** At `payment_ready`, takes over the agent's browser and pays. Attaches Sapiom Browser Pay, fills in the placeholder card, and submits checkout.  
   - **Sapiom does:** Sapiom Browser Pay swaps in the real card on its way to the merchant/payment processor.  
   - **Agent does:** Should not have the placeholder card placed in its prompt or logs. At `payment_ready`, MCP transaction tools return `payment.placeholder` to whoever called them; the docs recommend giving the agent a tool that runs payment code and letting that code read the placeholder itself.

5. **Completed / Confirm**  
   - **Sapiom does:** The purchase reads `completed` after Sapiom sent the card (as described in the high-level flow).  
   - **Agent does:** Confirms the order with the merchant and tells the user.  
   - **User may need to do:** For uncertain outcomes or human-actor actions indicated by `nextAction`, a person may need to intervene. The docs say to follow `nextAction` and stop/hand off in specific uncertain cases.

6. **Cancellation (if needed)**  
   - **Agent does:** Until your agent pays, it can cancel the purchase. The docs also provide specific caution: if a UCP update or cancellation is uncertain, stop and hand off to a person; if a browser cancellation is uncertain, read the transaction and resend the same cancellation with the same key only if it is not closed. Never start a new transaction to escape an uncertain outcome.

## What nextAction means

`nextAction` is the signal in each transaction result that tells your agent what to do next.

From the official documentation:

- Your agent follows `nextAction` until the purchase is `payment_ready`.
- For any result other than being ready to pay, the first-purchase guide instructs: "follow `nextAction` on the same transaction."
- The agent instructions state: "Follow the nextAction in each transaction result. Action links are secrets. Send each one only to the person `nextAction.actor` names."
- The checkout confirmation sample code shows handling specific `nextAction.type` values such as `closed`, `blocked`, `reconcile_checkout`, and `payment_submitted`, and also checks `nextAction.actor === "human"`.

**What this means in practice:** `nextAction` is the agent's control-flow instruction from Sapiom. It indicates the next required step or state. It may include a link/action that must be given only to the actor named by `nextAction.actor`.

**What not to overstate:** The docs do not define `nextAction` as a generic "AI reasoning" field; it is a transaction-result field to follow. I did not find a complete schema for all `nextAction` types in the four pages reviewed here, so specific field shapes beyond the examples shown should be verified against the Sapiom transaction/API reference documentation.

## Before you build

- [ ] **Understand the environment model.** Sandbox keys start with `sk_test_` and use the same addresses as live; sandbox is a separate environment with its own users and cards. Use test card numbers only there.
- [ ] **Separate keys by role.** Platform key stays in backend; agent gets one user's key per session; payment code uses the same user key. Never give agent the platform key. Never use one user's key for another user.
- [ ] **Plan user identity mapping.** Create a Sapiom user and user key for each of your users. The API refers to users as tenants (`tenantId`).
- [ ] **Design card/budget onboarding.** Users add cards and set budgets on Sapiom-hosted pages that show your brand. Never ask users for card number, expiry date, or CVV in chat.
- [ ] **Decide how the agent calls Sapiom.** Backends call REST API at `https://api.sapiom.ai/v1`; agents can also call hosted MCP tools at `https://api.sapiom.ai/v1/mcp/pay`. Both take key in `x-api-key` header.
- [ ] **Plan purchase-type selection.** Check the merchant before buying. Use `purchase.type ucp_checkout` only when the merchant check returns supported. Otherwise use `browser_checkout`.
- [ ] **Implement `nextAction` handling.** Follow `nextAction` in each transaction result. Treat action links as secrets and send only to `nextAction.actor`.
- [ ] **Handle idempotency and uncertainty.** Use one idempotency key per transaction. Resume unanswered create with same request and key. Follow the documented uncertainty rules for UCP/browser update/cancel and order confirmation.
- [ ] **Keep placeholder card data out of model/logs.** At `payment_ready`, let payment code read placeholder itself; do not put placeholder card in agent prompt or logs.
- [ ] **Define order confirmation behavior.** For `ucp_checkout`, report order as placed only when `order.outcome` is `confirmed`; if `unknown`, stop and hand off to a person. A `browser_checkout` purchase has no order confirmation (`order` is `null`): confirm the order on the merchant's page.

## Questions to answer before implementation

1. **How will your backend securely store and scope keys?** The platform key must stay in the backend, and each agent session must receive only the corresponding user's key.
2. **How will your agent receive and act on `nextAction`?** You need a reliable loop that follows `nextAction` until `payment_ready` or a terminal/human-hand-off state.
3. **Where does payment code run relative to the agent's browser?** The docs say payment code runs beside the agent's browser and uses Sapiom Browser Pay; your runtime architecture needs to support that.
4. **How will you handle uncertain transaction outcomes?** The docs give specific rules for uncertain UCP/browser cancellation and unknown order outcomes; your product needs human handoff paths.
5. **Which purchase type applies to your merchant flow?** You must check the merchant before buying and choose `ucp_checkout` only when supported; otherwise use `browser_checkout`.

## What this guide does not cover

This guide is an educational walkthrough, not a production payment implementation. It does not cover:

- Full API schemas, endpoint-by-endpoint request/response contracts, or all error cases.
- Production security/compliance implementation details beyond what the reviewed docs state.
- Complete MCP tool parameter/reference details.
- Full Sapiom Browser Pay SDK integration details.
- Webhook implementation, UI/UX design, or merchant-specific checkout behavior.
- Pricing, legal, or compliance advice.

For implementation, use the official Sapiom documentation and verify details against the current API reference.

## Sources

- [Agent purchases with Sapiom (Docs home)](https://docs.sapiom.ai/)
- [How an agent pays](https://docs.sapiom.ai/how-an-agent-pays)
- [First purchase](https://docs.sapiom.ai/first-purchase)
- [Sapiom API overview](https://docs.sapiom.ai/api-reference/overview)
- [Sapiom skill/rules referenced by docs](https://docs.sapiom.ai/skill.md) *(referenced in docs; not fully reviewed for this guide)*
- [Sapiom documentation index](https://docs.sapiom.ai/llms.txt) *(referenced in docs; not fully reviewed for this guide)*

## Fact-check summary

- **Based on official docs reviewed:** The four requested pages were fetched and used as the primary sources: Docs home, How an agent pays, First purchase, and API overview.
- **Role/key mapping grounded in docs:** Backend holds platform key and user keys; agent holds one user's key; payment code holds the same user key. Platform key and user key names/uses match API overview and how-an-agent-pays.
- **Flow grounded in docs:** Request/check/pay/completed flow reflects the home page "How it works" and "How an agent pays" sequence. `nextAction` handling, idempotency, secret action links, actor routing, and uncertainty rules are taken from documented agent instructions and examples.
- **No purchase claim:** This guide does not claim a purchase was made. No secrets or real API keys were included.
- **Inferred/structured for clarity:** The Mermaid diagram and the "Platform / Backend / Agent / Payment code" framing were organized for the requested mental model; where the docs use slightly different labels ("You", "Your backend"), I noted the mapping explicitly.

## Claims that require verification

- **Complete `nextAction` schema/types:** The docs show examples like `payment_ready`, `closed`, `blocked`, `reconcile_checkout`, `payment_submitted`, and `nextAction.actor == "human"`, but a full enumerated schema was not verified from the four pages reviewed. Verification needed against Sapiom transaction/API reference docs.
- **"Payment code" key handling in all implementations:** Docs say payment code holds the same user key and may read placeholder via transaction; exact secure implementation patterns should be verified against Browser Pay SDK and security docs.
- **Webhook registration permission details:** API overview states webhook registration needs platform key or team member and platform key uses `org.write`; I included it cautiously in the table context. Verification needed in Sapiom webhook documentation.
- **`browser_checkout` vs `ucp_checkout` full behavior differences:** The docs provide key rules (merchant check, order confirmation differences), but full flow differences were not exhaustively verified. Verification needed in Sapiom transaction/purchase-type documentation.
- **Budget duration/wording:** Home page says "budget for the next 30 days"; I retained it as documented, but product behavior/details should be verified against current card/budget docs.

## Suggested improvements to the guide

- **Add direct links to transaction and Browser Pay reference pages** after reviewing them, so `nextAction`, placeholder, and checkout confirmation steps can be described with exact field-level references.
- **Include a small "common mistakes" section** based on the docs' agent instructions (wrong key, leaking action links, starting new transaction on uncertainty, putting placeholder in prompt/logs).
- **Split Platform and Backend rows/roles more explicitly** if you want stricter alignment with Sapiom's own wording ("You" vs "Your backend").
- **Add a verified `nextAction` type table** once the transaction reference is reviewed, distinguishing agent-handled, human-handled, and terminal states.
- **After a real sandbox run, annotate the guide with observed evidence** (screenshots/redacted logs) and clearly label what was observed versus documented.
