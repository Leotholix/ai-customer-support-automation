# AI Customer Support Automation

**Portfolio project | Olayinka Taiwo Hassan**

An independent n8n demonstration of customer enquiry routing, employee assistance and access approval, using fictional data and no paid services.

## Explore the visual workflows

These are the recommended editions for viewing and importing the complete **public demonstration** workflows.

| Workflow | Nodes | Example checks | Importable JSON |
| --- | ---: | ---: | --- |
| Internal assistant | 8 | 3 | [View / download](workflows/01-internal-assistant.visual.json) |
| Registration and approval | 11 | 6 | [View / download](workflows/02-registration-approval.visual.json) |
| Customer assistant | 11 | 5 | [View / download](workflows/03-customer-assistant.visual.json) |
| Total | 30 | 14 | |

### View the decision paths without installing n8n

```mermaid
flowchart TD
  A[Run demo] --> B[Load sample enquiries]
  B --> C[Normalize message]
  C --> D{Needs human support?}
  D -->|Yes| E[Escalation response]
  D -->|No| F{Is greeting?}
  F -->|Yes| G[Welcome response]
  F -->|No| H{Has product code?}
  H -->|Yes| I[Look up fictional product]
  I --> J[Product response]
  H -->|No| K[Clarification response]
```

<details>
<summary>Internal assistant and access approval diagrams</summary>

```mermaid
flowchart TD
  A[Run demo] --> B[Load sample employee requests]
  B --> C{Access approved?}
  C -->|No| D[Access denied]
  C -->|Yes| E[Retrieve sample knowledge]
  E --> F{Answer available?}
  F -->|Yes| G[Knowledge response]
  F -->|No| H[Human handoff]
```

```mermaid
flowchart TD
  A[Run demo] --> B[Load sample access requests]
  B --> C{Registration request?}
  C -->|Yes| D{Valid fictional email?}
  D -->|Yes| E[Pending approval]
  D -->|No| F[Invalid email]
  C -->|No| G{Authorized reviewer?}
  G -->|No| H[Forbidden action]
  G -->|Yes| I{Pending registration?}
  I -->|No| J[Invalid state]
  I -->|Yes| K[Apply review decision]
```

</details>

## Run the visual editions locally

1. Open a visual workflow JSON link above and select **Download raw file**.
2. In a local n8n instance, create a new workflow and select **Import from File** from the editor menu.
3. Import the downloaded JSON and execute the workflow.
4. Inspect each terminal response node and compare the returned status with the expected status; the test cases should show `passed: true`.

No credentials are required. The visual editions passed all 14 synthetic cases in an independent JavaScript graph simulation; import and execution of these expanded editions in n8n remain to be verified.

## What this project demonstrates

- Customer enquiry routing, sample product lookup, clarification and escalation responses.
- Internal support with a simulated access gate and knowledge lookup.
- Registration and approval rules, including unauthorized approval attempts.
- Repeatable synthetic checks and visible decision paths.

The workflows run independently and do not share persistent state.

## Technologies and scope

**Included:** n8n, native conditional nodes, JavaScript demonstration logic, JSON and fictional test cases.

**Possible extensions:** LLM integration, PostgreSQL, authenticated messaging APIs, session memory and persistent audit logs. These integrations are not included in the public demo.

This is not a production deployment or live AI chatbot. Sample authorization flags are simulated, not trusted authentication. No original employer workflows, confidential data, credentials or internal endpoints are included.

## Additional material

- [Architecture and limitations](docs/ARCHITECTURE.md) (original baseline documentation)
- [Video recording guide](docs/DEMO-VIDEO.md)
- Case study and demonstration video: see the author's portfolio as available.

## Original logic-test baselines

The earlier two-node versions are retained for regression checks, not as the recommended visual walkthrough. All 14 embedded logic checks passed independently; the author also reported successful execution of the three baseline files in n8n.

- [Internal assistant baseline](workflows/01-internal-assistant.demo.json)
- [Registration and approval baseline](workflows/02-registration-approval.demo.json)
- [Customer assistant baseline](workflows/03-customer-assistant.demo.json)
