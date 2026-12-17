# Machinespeed Deploy

How Machinespeed deploys a sovereign AI workforce on infrastructure a company already owns. Public overview — no customer specifics.

## What Deploy is

Deploy is how Machinespeed puts an agent fleet into production inside your environment. A forward-deployed team installs the Machinespeed stack on your cloud accounts or machines, connects it to the systems the workflow touches, and proves the result against a baseline before anything scales.

## The stack

| Layer | Job | Where it lives |
|---|---|---|
| Harness | Picks the model for the work, carries memory, routes the task | Your instance |
| Environment | Runs each task in a sandbox with a record of the session, model call, and tool call | Your cloud or machines |
| Knowledge layer | Repos, docs, and folders indexed for people and agents | Stays in your environment |

Software under the service: [Conch](https://conchbox.app) (harness) and Quirq (environments), licensed through Machinespeed.

## Phases

| Phase | What happens | Time |
|---|---|---|
| 01 Partner intro | One-page brief; triage booked | Days |
| 02 Free triage | Is the workflow worth an audit? | One call |
| 03 Free audit | Engineers on site; deploy in your cloud; set the baseline | ~5 days |
| 04 30-day pilot | Build with your team; measure against the baseline | 30 days |
| 05 Scale | Train your people; hand off; grow what the numbers prove; quarterly KPI review | Ongoing |

## How work moves through a fleet

| Step | What happens |
|---|---|
| 01 Intake | A request arrives by email, ticket, or form and gets an owner and a deadline. |
| 02 Handoff | Agents pass work between roles; every step is on record. |
| 03 Human approval | A person reviews only what breaks a rule, then releases or returns it. |
| 04 System update | Approved work writes to the system of record (ERP, CRM). |
| 05 Report | The run reports units of work, cost per unit, and exceptions. |

*Example workflow. Steps vary by company.*

## Security posture

- Per-agent sandboxes with company-set file/command limits; passkey on every instance.
- Cloud KMS keys; delegated, per-agent permissions and context.
- Ephemeral containers for task length; air-gapped option for sensitive data.
- Governance control plane across every fleet; nothing external without approval.
- Built for SOC 2, GDPR and the EU AI Act (design intent; no certification held today).

Questions: [FAQ — IT and security](../faq/it-and-security.md) · Book: https://machinespeed.com/meet/matt-wright
