# AI Customer Support Automation

**Portfolio project | Olayinka Taiwo Hassan**

A small, independent demonstration of how customer enquiries, internal support requests and access approval can be automated with n8n.

## What this project demonstrates

- Customer enquiry routing, fictional product lookup and human handoff.
- Internal support with a simple access gate and a small knowledge base.
- Registration and approval rules, including checks for unauthorized approval attempts.
- Repeatable synthetic tests for expected responses and edge cases.

The examples run locally without API keys or paid services.

## Architecture

```mermaid
flowchart LR
    A[Customer request] --> B[Customer assistant]
    B --> C[Sample catalog]
    B --> D[Response or human handoff]
    E[Employee request] --> F{Approved?}
    G[Registration] --> H[Approval rules]
    H -. planned shared registry .-> F
    F -->|Yes| I[Internal assistant]
    F -->|No| J[Request access]
    I --> K[Sample knowledge base]
```

This diagram describes the conceptual architecture. The three included workflows run independently; they do not share persistent state.

## Try the demos

| Workflow | What it covers | Synthetic checks |
| --- | --- | --- |
| [Internal assistant](workflows/01-internal-assistant.demo.json) | Access, knowledge lookup, fallback | 3 |
| [Registration and approval](workflows/02-registration-approval.demo.json) | Email validation, approval and rejection | 6 |
| [Customer assistant](workflows/03-customer-assistant.demo.json) | Greetings, lookup, clarification and escalation | 5 |

1. Open a local n8n instance.
2. Download one of the workflow JSON files and import it into n8n.
3. Open the imported workflow and click **Execute workflow**.
4. Inspect the output of the Code node. Each example should return `passed: true`.

The embedded JavaScript was executed independently against all 14 included test cases, and all passed. Import and execution in an actual n8n instance have not yet been verified.

## Technologies

**Included:** n8n workflow definitions, JavaScript-based demonstration logic, JSON and synthetic test cases.

**Possible extensions:** conversational AI using an LLM, a PostgreSQL knowledge store, authenticated messaging APIs, session memory and persistent audit logs. These integrations are not included in this public demo. See [architecture and limitations](docs/ARCHITECTURE.md).

## Scope and privacy

This is a standalone portfolio demonstration using fictional data. It contains no employer workflows, real customer information, credentials, internal endpoints or proprietary content. It is not a production-ready chatbot. The sample access and approval flags are simulated, not trusted authentication.

## Portfolio materials

A companion case study and screen-recorded demo can be added once they are reviewed and ready for public sharing.
