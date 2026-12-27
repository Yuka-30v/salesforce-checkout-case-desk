# Dynamics 365 vs Salesforce: the same problem, built twice

I built a fix for the same store problem twice: first in Microsoft Dynamics 365 (Dataverse), then in Salesforce. Loyalty cards fail to scan at self-checkout, staff work around it by hand, and nothing is recorded.

- Dynamics version: [dynamics-checkout-issue-tracker](https://github.com/Yuka-30v/dynamics-checkout-issue-tracker), built over two weeks in November 2026
- Salesforce version: this repository, built from November to December 2026

This page compares how each platform handled each part of the job, based on what I actually built and tested. It is not a general ranking of the two products.

## At a glance

| Area | Dynamics 365 (Dataverse) | Salesforce |
|---|---|---|
| Main record | Custom table: Checkout Issue | Standard Case object |
| Machines | Custom Machine table | Custom Machine object |
| Case types | One table, Error type choice column | Record types: Payment, Loyalty, Device |
| Status | Custom Issue status column (New, Escalated, Resolved) | Standard Case Status |
| Who sees what | Table ownership plus security roles | Org-wide defaults, role hierarchy, profiles and permission sets |
| Rules on data | Business rules with Entity scope | Validation rules |
| Automation | Power Automate cloud flow | Record-triggered flows |
| Routing | None, escalated issues shown in a view | Queues and an assignment rule |
| Customer email | Not built, Mail connector restricted on the trial | Email-to-Case with an auto-reply |
| Reporting | Charts and a classic dashboard | Reports and a dashboard |
| Sample data | 42 issues, Import from CSV | 100 cases, Data Loader |
| Deployment | Solution with managed and unmanaged exports, solution checker | Not covered |
| UAT | 14 tests: 12 Pass, 2 Pass with note | 46 tests: 44 Pass, 2 Not run |

## What carried over from Dynamics to Salesforce

- **A lookup, not free text, for the machine.** My Dynamics test data had "SCO-1" and "SCO 1" for the same machine. In Salesforce I started with a Machine object and a lookup, and added a filter so a case can only pick machines from its own store.
- **Machines with history can't be deleted.** Restrict delete in Dynamics, "Don't allow deletion" in Salesforce.
- **Shared reference data, private work.** In Dynamics, Machine was organisation-owned and Checkout Issue was user-owned. In Salesforce, Machine is Public Read Only and Case is Private.
- **Alert once, not every time.** The Dynamics flow escalated when the count reached exactly 5, not "5 or more". The Salesforce flows run only when a record is updated to meet the conditions.
- **Test as the real user.** Most gaps in both projects only appeared when I signed in as the staff test user or imported data.

## Where the platforms differed

### Required fields: the same lesson, in opposite directions

In Dynamics, a column set to Business required is only enforced on forms. An import saved an issue with no error type, so I added Entity-scope business rules to protect the data itself.

In Salesforce, a field set to Required is enforced everywhere, including Email-to-Case. Making Store required would have silently blocked emailed cases, because a customer's email doesn't say which store. I changed it to a validation rule that skips emailed cases.

Lesson: on any platform, find out exactly where a "required" setting is enforced before relying on it.

### Who sees what

Dynamics combines table ownership with security roles. Each privilege has a depth (User or Organization), so a supervisor saw all issues through an Organization-level Read privilege. Roles had to start as a copy of Basic User, and linking a lookup needed Append and Append To.

Salesforce separates the pieces. The org-wide default decides the baseline (Case is Private), the role hierarchy decides who sees more (a supervisor sees the team's cases), and profiles and permission sets decide what a user can do. I kept the profile for the app, layouts and record types, and put object permissions in permission sets.

Both stopped staff deleting records. Dynamics still let staff Deactivate their own issues, which only needs Write, so I hid the button and noted it as a UI-level fix. In Salesforce no one except the admin has Delete on Case.

### Automation and notifications

Dynamics used a Power Automate cloud flow. My first design emailed the supervisor, but the Mail connector is restricted on new tenants, the Gmail connector can't be combined with Dataverse in one flow, and Office 365 Outlook needed a mailbox the trial didn't have. The flow now sets the issue to Escalated, and supervisors watch a view.

Salesforce flows run inside the platform. One moves escalated Device cases to the Vendor Repair Queue. The other uses a scheduled path to create a task for the supervisor if a High priority case is still New 4 hours after it was opened. Neither needed an outside connector.

### Routing and customer email

The Dynamics version had no routing: staff logged issues and supervisors watched the Escalated view. Salesforce added two queues, an assignment rule for emailed cases and an auto-reply with the case number. This came mostly from configuration, because Case is built for support work.

### Reporting and security

In Dynamics, row-level security applied to charts automatically: the same dashboard showed staff only their own issues.

In Salesforce I had to choose who the dashboard runs as. Running it as the admin would have shown every case to everyone, so it runs as the viewer.

### Importing data

| | Dynamics | Salesforce |
|---|---|---|
| Tool | Import from CSV in the app | Data Loader |
| Lookup to Machine | Matched by Machine code, the name users see | Loaded by record ID, exported from the org first |
| Automation during import | Turned the flow off, so 42 rows wouldn't trigger it | Kept on, and designed the file so only 2 cases would create tasks |
| Dates | Written year-first to avoid a day and month mix-up I had already hit | Created dates set with the Set Audit Fields permission. Closed Date can't be set |
| Bad rows | 3 deliberately bad rows, each rejected with its own reason | 5-row test load first, then 95 rows with 0 errors |

### Administration and deployment

The Dynamics project went further here. It had auditing at environment, table and column level, a solution checker run with 0 issues, version numbers and managed and unmanaged exports. Before exporting, I removed an unused Mail connection reference so the package wouldn't depend on a restricted connector.

The Salesforce project did not cover deployment. It was built directly in one Developer Edition org, with no change sets, packages or field history tracking. These are the next things to learn.

## What I'd say in an interview

- The business problem and the data model were the same. Most of the design work was deciding who owns what, what must be enforced and where, and what should happen automatically.
- Dynamics made me think harder about solutions and deployment. Salesforce made me think harder about sharing, because the org-wide default, role hierarchy and permissions each control a different part of access.
- The most useful habit from both projects: read where a setting is actually enforced, then test it as the real user and with an import, not just through the admin's form.
