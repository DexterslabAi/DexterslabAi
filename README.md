# Rahul Dilip Kumar

**Finance and GBS transformation professional | Manager, Technology and Transformation | Dublin, Ireland**

I work on finance operations change: Procure to Pay, Record to Report, ERP processes and Global Business Services delivery. On this profile I build working AI tools for the finance problems I see most often, using Python with Claude as the AI agent.

Each tool follows the same principle: **the agent investigates and recommends, a person decides.** The agent has read-only access, every decision needs human approval, duties are separated, and every check and action is written to an audit trail.

---

## Featured builds

### R2R Control Centre
**An AI agent that runs the month-end close checks and prepares every exception for a controller to decide.**

[Live demo](https://dexterslabai.github.io/month-end-close-copilot/) · [Repository](https://github.com/DexterslabAi/month-end-close-copilot)

[![R2R Control Centre home page](https://raw.githubusercontent.com/DexterslabAi/month-end-close-copilot/main/docs/screenshots/00-home.png)](https://dexterslabai.github.io/month-end-close-copilot/)

- Screens balance sheet reconciliations, manual journals, P&L variances, accruals and the close calendar
- Flags self-approved journals, unexplained reconciliation differences and unexplained cost movements
- Drafts correcting journals and variance commentary; nothing is posted by the agent
- Workday plan with live RAG status, reconciliation certification, period lock and an audit evidence pack

### AP Control Centre (AP Invoice Exception Agent)
**An AI agent that checks every supplier invoice, vendor master change and payment run before money leaves the bank.**

[Live demo](https://dexterslabai.github.io/ap-invoice-exception-agent/) · [Repository](https://github.com/DexterslabAi/ap-invoice-exception-agent)

[![AP Control Centre home page](https://raw.githubusercontent.com/DexterslabAi/ap-invoice-exception-agent/main/docs/screenshots/00-home.png)](https://dexterslabai.github.io/ap-invoice-exception-agent/)

- Three-way match, duplicate invoices, bank detail changes, VAT, payment terms and sanctions screening
- Failed invoices are blocked from payment until a person reviews the agent's recommendation
- Payment run proposed, approved and released by three different people
- Excel evidence pack of every check and decision, with a SHA-256 fingerprint

---

## How every tool is built

| Principle | In practice |
|---|---|
| **Human approval** | The agent recommends; a named person approves, overrides or reassigns |
| **Segregation of duties** | Preparer, approver and releaser are different roles, enforced in the app |
| **Read-only agent access** | The agent uses lookup tools only and cannot post or pay |
| **Audit trail** | Every check, lookup and decision is logged and exportable |
| **Synthetic data only** | No client, employer or personal data |
| **Runs without an API key** | Offline mode so every demo works in the browser |
| **Tested** | Automated tests, accessibility checks (WCAG 2.2 AA) and CI on every change |

## In progress

- **GBS SLA and Attrition Command Centre:** service level and attrition risk tracking for shared service centres
- **Finance MCP Server:** read-only finance data tools that any AI agent can use under the same controls
- **P2P Policy Assistant:** answers procurement and payables policy questions with references to the source policy

## Skills

`Procure to Pay` · `Record to Report` · `Month-end close` · `Internal controls` · `GBS operations` · `SAP S/4HANA` · `Python` · `Claude` · `Claude Code` · `MCP` · `RAG`

## Contact

[LinkedIn](https://www.linkedin.com/in/drahulkashyap90)

*All projects are personal work built on synthetic data. They are not affiliated with any employer or client.*
