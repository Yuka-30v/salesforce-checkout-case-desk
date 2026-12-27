# Checkout Case Desk (Salesforce)

A Salesforce Service app for logging, routing and escalating checkout issues in a retail store, built on the standard **Case** object.

> Status: complete (November to December 2026). Built in a Salesforce Developer Edition org with 100 sample cases.

![Checkout Health dashboard](screenshots/26-dashboard-checkout-health.png)

## The problem

At the supermarket where I work, customers' loyalty app or loyalty card often fails to scan at the self-checkout machines. I first noticed it after a machine software update.

Today the workaround is:
- staff enter the card number by hand (I estimate 20+ times per shift),
- the fault is reported verbally to a supervisor,
- nothing is recorded, so nobody can see how often it happens, at which machines, or whether it is getting better or worse.

**Goal:** give staff a fast way to log each issue, route it to the right people, escalate urgent ones automatically, and give supervisors data instead of anecdotes.

## Users

| Role | What they need |
|---|---|
| **Checkout Agent** | Log an issue in under a minute; see and update their own cases |
| **Supervisor** | See all the team's cases; be alerted when an urgent case is left untouched; see trends by store, type and machine |

## Requirements and how they were built

| ID | Requirement | Built with |
|---|---|---|
| R1 | An agent can log a checkout issue as a Case with Touchpoint, Store, Machine, Payment Method, Error Code and a description | Custom fields, a Machine object with a filtered lookup, page layouts per record type |
| R2 | Cases are split into three types: **Payment**, **Loyalty**, **Device** | Record types and support process |
| R3 | Cases that arrive by email go to the Checkout Desk queue. Device cases that staff can't fix are moved to the Vendor Repair queue | Two queues, an assignment rule, a record-triggered flow |
| R4 | Error Code is required when the case reason is a payment failure | Validation rules |
| R5 | A High-priority case left untouched for 4 hours creates a task for the Supervisor | Record-triggered flow with a scheduled path |
| R6 | Customers can report a problem by email, which creates a case and sends an automatic reply | On-Demand Email-to-Case, auto-response rule |
| R7 | A dashboard shows open cases by type, average case age, cases by store and cases by machine | Four reports and the Checkout Health dashboard |
| R8 | Agents see only their own cases; Supervisors see the whole team's | Private case sharing, role hierarchy, permission sets |

## Key design decisions

Full reasoning, screenshots and tests for each decision: [docs/DESIGN.md](docs/DESIGN.md)

- **Standard Case object, not a custom one.** Status, queues, assignment and Email-to-Case come built in, so most requirements are met with configuration.
- **Machine as a lookup to a custom object.** In my Dynamics 365 version, free-text machine names split one machine into "SCO-1" and "SCO 1". A lookup with a store filter prevents that.
- **R3 rewritten after checking how the store works.** All three case types are handled first by the same staff, so routing by type at creation added steps for no reason. Only unfixable machine faults change hands.
- **Profiles for what users see, permission sets for what they can do.** No one has View All on Case, so what a supervisor sees comes only from the role hierarchy.
- **No hard-coded IDs in flows.** Record types are checked by developer name, and the queue and supervisor are looked up by name and role.
- **The dashboard runs as the viewer.** An agent sees counts for their own cases, a supervisor for the team's. Running it as the admin would have shown every case to everyone.

## What testing and the data showed

- **46 UAT tests, 44 passed, 0 failed, 2 not run** (each with a reason). See [UAT.md](UAT.md).
- Flow **debug** caught a broken role filter before go-live.
- A default **"last 30 days" filter** would have hidden old open cases from agents. Every test passed until I checked the filter itself.
- The **Default Case Owner** was a system user nobody logs in as, so unmatched cases would have been lost.
- A **required Store field** would have silently blocked emailed cases. It became a validation rule that skips email.
- The **reports** showed cases with no store, and test cases distorting the machine counts.
- The **Data Loader import** showed that automation runs on imported records, Closed Date can't be set on import, and a few old cases can push the average case age far above normal.

## Documents

| Document | What it contains |
|---|---|
| [docs/DESIGN.md](docs/DESIGN.md) | Data model, every design decision, screenshots and tests |
| [USER_STORIES.md](USER_STORIES.md) | 10 user stories with acceptance criteria |
| [UAT.md](UAT.md) | User acceptance tests for each acceptance criterion, and the defects found |
| [KPIS.md](KPIS.md) | 5 support KPIs, how each is calculated, and the data gaps found |
| [data/cases_export.csv](data/cases_export.csv) | 108 exported sample cases, for SQL and Power BI analysis |
| [docs/COMPARISON.md](docs/COMPARISON.md) | How the same problem was built in Dynamics 365 and Salesforce |

## Salesforce features used

Custom objects and fields, global value sets, lookup filters, record types, page layouts, Lightning App Builder, list views, profiles, permission sets, roles, organization-wide defaults, sharing rules, queues, assignment rules, validation rules, record-triggered flows with scheduled paths, Email-to-Case, auto-response rules, reports, dashboards and Data Loader.

## Out of scope

- Fixing the machines themselves (cases record and route the fault; repairs happen elsewhere)
- Integration with the real checkout system (sample data only)

## Build progress

- [x] Store global value set and Machine object
- [x] Custom Case fields, Machine lookup (with lookup filter) and record types (R1, R2)
- [x] Page layouts, Lightning app, list views
- [x] Security model: Agent and Supervisor users, roles, Case OWD = Private (R8)
- [x] Queues and assignment rules (R3)
- [x] Validation rules (R4, and a Self-checkout case must have a Machine)
- [x] Escalation and vendor repair flows (R3, R5)
- [x] Email-to-Case (R6)
- [x] Reports and dashboard (R7), plus a custom Home page to replace the default sales Home
- [x] Sample data import with Data Loader
- [x] UAT
- [x] Dynamics vs Salesforce comparison: [docs/COMPARISON.md](docs/COMPARISON.md)

## Related

- Dynamics 365 version: [dynamics-checkout-issue-tracker](https://github.com/Yuka-30v/dynamics-checkout-issue-tracker)
