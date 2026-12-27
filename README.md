# Checkout Case Desk (Salesforce)

A Salesforce Service app for logging, routing and escalating checkout issues in a retail store, built on the standard **Case** object.

> Status: in progress (started November 2026)

## 1. The problem

At the supermarket where I work, customers' loyalty app or loyalty card often fails to scan at the self-checkout machines. I first noticed it after a machine software update.

Today the workaround is:
- staff enter the card number by hand (I estimate 20+ times per shift),
- the fault is reported verbally to a supervisor,
- nothing is recorded, so nobody can see how often it happens, at which machines, or whether it is getting better or worse.

**Goal:** give staff a fast way to log each issue, route it to the right people, escalate urgent ones automatically, and give supervisors data instead of anecdotes.

## 2. Users

| Role | What they need |
|---|---|
| **Checkout Agent** | Log an issue in under a minute; see and update their own cases |
| **Supervisor** | See all the team's cases; be alerted when an urgent case is left untouched; see trends by store, type and machine |

## 3. Requirements

| ID | Requirement | Priority |
|---|---|---|
| R1 | An agent can log a checkout issue as a Case with Touchpoint, Store, Machine, Payment Method, Error Code and a description | Must |
| R2 | Cases are split into three types: **Payment**, **Loyalty**, **Device** | Must |
| R3 | Cases that arrive by email go to the Checkout Desk queue. Device cases that staff can't fix are moved to the Vendor Repair queue for an external repair | Must |
| R4 | Error Code is required when the case reason is a payment failure | Must |
| R5 | A High-priority case left untouched for 4 hours creates a task for the Supervisor | Should |
| R6 | Customers can report a problem by email, which creates a case and sends an automatic reply | Could |
| R7 | A dashboard shows open cases by type, average case age, cases by store and cases by machine | Must |
| R8 | Agents see only their own cases; Supervisors see the whole team's | Must |

User stories and acceptance criteria for each requirement: [USER_STORIES.md](USER_STORIES.md)

Support KPIs and how each is calculated: [KPIS.md](KPIS.md)

User acceptance testing, one test per acceptance criterion: [UAT.md](UAT.md)

## 4. Data model

Standard object: **Case**. Custom fields:

| Field label | API name | Type | Values / notes |
|---|---|---|---|
| Touchpoint | `Touchpoint__c` | Picklist | Self-checkout, Staffed till, Loyalty app |
| Store | `Store__c` | Picklist | Store A, Store B, Store C, Store D |
| Machine | `Machine__c` | Lookup (Machine) | Links each case to one machine record, so counts per machine are reliable. Machines that have cases can't be deleted, which protects the history. |
| Payment Method | `Payment_Method__c` | Picklist | Card, Contactless, Cash, Loyalty points |
| Error Code | `Error_Code__c` | Text | Required for payment failures (R4) |

Record types on Case: **Payment**, **Loyalty**, **Device**.

Standard field changes:
- add a **Payment Failure** value to **Case Reason** (used by R4)
- add an **In store** value to **Case Origin**, because most cases are logged by staff in the store, not by phone, email or web

Custom object: **Machine** (`Machine__c`), one record per checkout machine.

| Field label | API name | Type | Values / notes |
|---|---|---|---|
| Machine Name | `Name` | Text | e.g. SCO-03 |
| Store | `Store__c` | Picklist | Store A, Store B, Store C, Store D |

Store values come from a Global Value Set, shared by Case and Machine.
A lookup filter on Case.Machine__c only shows machines from the case's store.

#### Built in Salesforce

**Machine object**

![Machine custom object details](screenshots/02-machine-object.png)

**Custom fields on Case**

![Case fields: Touchpoint, Store, Machine, Payment Method, Error Code](screenshots/04-case-custom-fields.png)

**Record types:** staff choose the case type before the form opens, with a description for each.

![Record type picker: Payment, Device, Loyalty](screenshots/07-case-record-types.png)

- Each record type has its own page layout. Fields that do not apply are removed (Loyalty has no Payment Method or Error Code, Device has no Payment Method). Case Record Type is shown on every layout so agents can correct a misclassified case.
- Web Email is always on the layout in Salesforce, so it sits in a "Reported by Email" section for future Email-to-Case.

  Page layouts by record type:

| Payment | Loyalty | Device |
|---|---|---|
| ![Payment case layout](screenshots/08-layouts-by-record-type-payment.png) | ![Loyalty case layout](screenshots/08-layouts-by-record-type-loyalty.png) | ![Device case layout](screenshots/08-layouts-by-record-type-device.png) |

Payment shows both Payment Method and Error Code. Loyalty shows neither, because a scan failure has no payment or terminal error. Device shows Error Code but not Payment Method, because a machine fault can raise an error code before any payment is made.

## 5. Design decisions

### Why the standard Case object
In my Dynamics 365 version (Checkout Issue Tracker), I built two custom tables,
Checkout Issue and Machine, and created my own Issue status column.

For Salesforce I used the standard Case object instead. It already comes with
status, priority, owner, queues, assignment rules, escalation rules and
Email-to-Case. That means most of my requirements (R3, R5, R6) are met with
configuration rather than custom build, which keeps the org simpler to maintain
and closer to how a real support team uses Service Cloud.

### Case Origin vs a custom "Touchpoint" field
Case already has a standard field, Case Origin, so before adding anything I
checked whether it could do the job. It can't: Origin records *how* a problem
was reported (phone, email, web), while I also need *where* the fault happened
(self-checkout, staffed till, loyalty app). 
A customer can email about a
self-checkout fault, so the two values are independent.

Decision: keep Case Origin for the reporting route, and add one custom picklist,
Touchpoint (`Touchpoint__c`), for where the fault happened. I renamed my
original "Channel" field to Touchpoint because "channel" is easily confused
with Origin.

### Machine: why a custom object instead of the standard Asset
Case already links to the standard **Asset** object, so I checked it first.
Asset is designed to track products that customers have bought and installed,
and every asset must belong to an Account or Contact. In this project the
machines belong to the store, not to a customer. Using Asset would mean
registering stores as Accounts, which would mix real customers with stores
and skew reports such as the total number of customers.

If I were building this for a self-checkout manufacturer supporting
supermarket chains as its customers, Asset would be the right choice.

Decision: use a custom **Machine** object, as in my Dynamics version.

### Keeping Store consistent between Case and Machine
In my Dynamics version, staff typed machine names as free text, so the same
machine was recorded as both "SCO-1" and "SCO 1" and the counts per machine
were wrong. I fixed it by creating a Machine table and linking issues to it
with a lookup. The Machine lookup here prevents that problem from the start.

Storing Store on both Case and Machine creates two new risks:
1. The two store lists drift apart (for example, a new store added to Case
   but not to Machine).
2. A single case contradicts itself: the case says Store A, but the machine
   selected belongs to Store B.

I keep Store on Case because some cases, such as loyalty app issues, have
no machine. I considered a formula field that copies Store from the Machine,
but rejected it because Store would be empty whenever no machine is linked.

Decision: a **Global Value Set** defines the store list once for both
objects (risk 1), and a **lookup filter** on Case only shows machines from
the case's store (risk 2).

**Evidence**

One store list, used by both objects (risk 1):

![Store global value set used by Case and Machine](screenshots/03-store-shared-by-case-and-machine.png)

The lookup filter on Case.Machine (risk 2):

![Lookup filter: Machine Store equals Case Store](screenshots/05-machine-lookup-filter.png)

Test: a Store B case can't select SCO-01, a Store A machine. The wrong machine isn't offered at all.

![Searching SCO-01 on a Store B case finds no machines](screenshots/06-lookup-filter-blocks-wrong-store.png)

### Lightning app and list views
The Checkout Case Desk app uses Standard navigation (Home, Cases, Machines, Reports, Dashboards). Console navigation suits agents who work many cases in tabs at once. This desk is small, so Standard keeps it simple.

Three list views, prefixed with "Desk -" so they don't clash with the standard Salesforce views of the same name:
- **Desk - My Open Cases**: an agent's own open cases
- **Desk - All Open Cases**: every open case, with Case Owner, for the supervisor
- **Desk - High Priority Open**: open cases with High priority

"Open" means any status that is not closed, so Escalated cases stay visible. Touchpoint is shown next to Machine, because Machine is only filled for Self-checkout cases. Staffed till cases have no machine.

**Known limitation:** in Lightning, a column sort is saved per user. Oldest-first can't be set as the default for everyone, so each user clicks Date/Time Opened once.

A default "last 30 days" filter was left on Desk - My Open Cases. Every test passed, because all cases were recent, but any case open for more than 30 days would have disappeared from the agent's list. I removed it.

The app, with a Payment case open (Touchpoint, Store, Machine, Payment Method and Error Code on the layout):

![Checkout Case Desk app](screenshots/09-checkout-case-desk-app.png)

Desk - All Open Cases, oldest first. The Escalated case is included, the Closed test case is not, and the Staffed till case has no machine:

![Desk - All Open Cases list view](screenshots/10-case-list-views.png)

### Security model (R8)
Profiles control what users see, permission sets control what they can do.

| Part | Setting |
|---|---|
| Profile: Checkout Desk User | App, tabs, record types (default Payment), page layouts. No Case permissions |
| Permission set: Desk Agent | Case Read, Create, Edit. Machine Read only |
| Permission set: Desk Supervisor | Case Read, Create, Edit. Machine Read, Create, Edit |
| Case OWD | Private |
| Machine OWD | Public Read Only |
| Roles | SVP, Customer Service & Support > Desk Supervisor > Desk Agent |

Decisions:
- Nobody except the admin can delete a case, so the history is kept.
- Only supervisors maintain the machine list. If agents could add machines, the "SCO-1 / SCO 1" problem would come back.
- No one has View All or Modify All on Case. What a supervisor sees comes from the role hierarchy, so R8 can't be bypassed by a permission.
- Desk Supervisor sits under SVP, Customer Service & Support, next to the other support teams.

Role hierarchy:

![Role hierarchy](screenshots/11-role-hierarchy.png)

Sharing settings. Case is Private and Machine is Public Read Only. Checkout Desk User is not in the sharing overrides list, so agents and supervisors can't bypass Private sharing:

| Case | Machine |
|---|---|
| ![Case sharing setting](screenshots/12-sharing-settings-case.png) | ![Machine sharing setting](screenshots/12-sharing-settings-machine.png) |

Tested with Login As:

| Test | Expected | Result |
|---|---|---|
| Agent opens Desk - All Open Cases | Only the agent's own case | Pass |
| Agent opens a machine | No Edit button | Pass |
| Agent opens a case | No Delete | Pass |
| Supervisor opens Desk - All Open Cases | Own case and the agent's case | Pass |
| Agent after the supervisor creates a case | Still one case, the supervisor's is hidden | Pass |
| Supervisor opens a machine | Can edit | Pass |

The same list view shows 1 case to the agent and 2 to the supervisor. A list view decides how cases are shown, sharing decides which cases each user can see.

| Agent | Supervisor |
|---|---|
| ![Agent view](screenshots/13-agent-view.png) | ![Supervisor view](screenshots/14-supervisor-view.png) |

### Queues and assignment (R3)
R3 first said "route new cases to a queue by type". I checked how the store actually works. Payment, loyalty and device issues are all handled first by the same checkout staff. Only a machine fault that staff can't fix changes hands, and a supervisor calls the external repair company. So routing by type at creation would add steps without a reason, and I rewrote R3.

| Situation | Owner | How |
|---|---|---|
| Staff log a case at the till | The staff member who logged it | No routing, they resolve it |
| A case arrives by email (R6) | Checkout Desk Queue | Assignment rule: Case Origin = Email |
| A device fault staff can't fix | Vendor Repair Queue | Flow when a Device case is Escalated (planned) |
| No rule matches | Checkout Desk Queue | Default Case Owner in Support Settings |

Decisions:
- Queue members are set by role, so a new agent joins the queue as soon as they get the Desk Agent role.
- Only Desk Supervisor is in the Vendor Repair Queue, because supervisors contact the repair company.
- Both queues grant access using hierarchies, so the support SVP can see queue-owned cases too.
- The Default Case Owner was a system user that nobody logs in as. Any case that matched no rule would have been lost there, so it now goes to the Checkout Desk Queue.
- The "Assign using active assignment rule" checkbox is hidden on every layout. If it ran on every save, a case staff logged at the till would be moved to the queue each time they edited it. Test B below shows this.

![Queues](screenshots/15-queues.png)
![Assignment rule](screenshots/16-assignment-rule.png)

Test, with the checkbox shown on the Payment layout for the test only:

| Case | Origin | Checkbox | Owner after save |
|---|---|---|---|
| A | Email | On | Checkout Desk Queue (rule matched) |
| B | In store | On | Checkout Desk Queue (no match, Default Case Owner) |
| C | In store | Off | Yuka Gega (rule not run) |

![Routing test](screenshots/17-routing-test.png)

Case A's history: the assignment rule moved it to the queue, then Test Agent accepted it:

![Case history](screenshots/18-routing-history.png)

### Validation rules (R4)
A validation rule describes the situation to block, not the correct one. The rule fires when its formula is true.

| Rule | Formula | Error shown at |
|---|---|---|
| Error_Code_Required_for_Payment_Failure | `AND(ISPICKVAL(Reason, "Payment Failure"), ISBLANK(Error_Code__c))` | Error Code field |
| Machine_Required_for_Self_checkout | `AND(ISPICKVAL(Touchpoint__c, "Self-checkout"), ISBLANK(Machine__c))` | Machine field |

Decisions:
- Errors appear under the field, not at the top of the page, so staff see exactly what to fix.
- The Machine rule came from a list view check: a self-checkout case with no machine can't be counted per machine. Staffed till cases are not affected, because they have no machine.
- Loyalty cases can't select Payment Failure as a reason. The Loyalty layout has no Error Code field, so the rule would have blocked the save with no field to fill in.

| Test | Expected | Result |
|---|---|---|
| Payment Failure, no Error Code | Error under Error Code | Pass |
| Payment Failure, Error Code E 104 | Saves | Pass |
| Self-checkout, no Machine | Error under Machine | Pass |
| Staffed till, no Machine | Saves | Pass |

| Error Code rule | Machine rule |
|---|---|
| ![Error Code rule](screenshots/19-validation-error-code.png) | ![Machine rule](screenshots/20-validation-machine.png) |

### Flows (R3, R5)
Two record-triggered flows. Neither uses a hard-coded ID: record types are checked by developer name, and the queue and the supervisor are looked up by name and role.

| Flow | When it runs | What it does | Optimized for |
|---|---|---|---|
| Device Escalated to Vendor Repair | A Device case becomes Escalated | Owner becomes the Vendor Repair Queue | Fast Field Updates, because it only changes the case itself |
| High Priority Case Waiting 4 Hours | 4 hours after a High priority case with status New was opened | Creates a task for the user with the Desk Supervisor role | Actions and Related Records, because it creates a task and uses a scheduled path |

Decisions:
- Both flows run only when a record is updated to meet the conditions, so an edit to a case that already meets them does not run the flow again.
- The 4 hours are counted from when the case was opened, not from when it became High priority. If a case is raised to High 3 hours after it was opened, the supervisor gets the task 1 hour later. The target is to deal with a case within 4 hours of it being reported.
- The scheduled path checks that the case still meets the conditions when it runs. If an agent changes the status to Working within 4 hours, no task is created.
- The supervisor is found by role, not by name, so the flow keeps working when the supervisor changes. If nobody has the role, the flow ends without an error.
- Debug caught a bug before go-live: the role ID filter held the text of the element name instead of a reference to it. Fixed in version 2.

Known limitation: if the Vendor Repair Queue is renamed, the first flow can't find it and the case save fails. A Decision check would prevent this.

![Device Escalated to Vendor Repair](screenshots/21-flow-vendor-repair.png)

Test D: a Device case changed from New to Escalated moved to the Vendor Repair Queue:

![Vendor repair test](screenshots/22-flow-vendor-repair-test.png)

Agents can read cases in the Vendor Repair Queue but not edit them, through a read-only sharing rule:

![Agent read only](screenshots/23-agent-read-only.png)

The flow, active as version 2:

![High Priority Case Waiting 4 Hours](screenshots/24-flow-high-priority.png)

A debug run of the 4-hour path. The blue line shows the path taken: the supervisor was found and the task was created:

![Debug run](screenshots/25-flow-debug.png)

| Test | Expected | Result |
|---|---|---|
| Device case changed to Escalated | Owner becomes Vendor Repair Queue | Pass |
| Payment case changed to Escalated | Owner does not change | Pass |
| Escalated case taken by a supervisor, then edited | Owner stays the supervisor | Pass |
| Agent edits a Vendor Repair Queue case | Blocked, read only | Pass |
| High / New case left for 4 hours | Task for the supervisor | Pass |
| High / New case changed to Working within 4 hours | No task | Pass |
| High Device case escalated within 4 hours | No task | Pass |
| Case older than 4 hours raised to High | Task right away | Pass |

### Email-to-Case and auto-reply (R6)
Customers email the support address. On-Demand Email-to-Case creates a case, the auto-response rule sends a reply with the case number, and the assignment rule puts the case in the Checkout Desk Queue for an agent to accept.

| Step | Setting |
|---|---|
| Routing address | Case Origin = Email. Case Owner left blank, so the assignment rule decides |
| Auto-response rule | Case Origin = Email, template with the case number |
| Assignment rule | Case Origin = Email goes to the Checkout Desk Queue |

Decisions:
- Store was first made a required field. A required field also applies to Email-to-Case, so emailed cases would have failed without the customer being told. Store is now required by a validation rule that skips emailed cases. The agent adds the store after accepting the case.
- The auto-reply only goes to emailed cases, so staff-logged cases never send email to customers.
- Emailed cases get the default record type, Payment. The agent checks the type when accepting and changes it if needed.
- Salesforce does not allow the routing address and the reply's From address to be the same, to prevent email loops.

Known limitation: a customer usually doesn't know which machine they used. A self-checkout case needs a machine, so the agent has to find it, for example from the payment time, before setting the touchpoint.

| Test | Expected | Result |
|---|---|---|
| Customer emails the support address | Case created with Origin Email | Pass |
| Same case | Auto-reply with the case number | Pass |
| Same case | Owner is the Checkout Desk Queue | Pass |
| Same case, no store | Case still created | Pass |
| Agent accepts the case | Owner becomes the agent | Pass |

![Home page](screenshots/29-home-page.png)

![Auto-response rule](screenshots/30-auto-response-rule.png)

![Emailed case](screenshots/31-email-to-case.png)


### Reports and dashboard (R7)
Four reports in a Checkout Desk Reports folder, shared with Desk Supervisor and the roles below it. The Checkout Health dashboard shows one chart for each.

| Component | Report | Grouped by | Chart |
|---|---|---|---|
| Open cases by type | Open Cases by Type | Case Record Type | Donut |
| Cases by machine | Cases by Machine | Machine | Horizontal bar, highest first |
| Cases by store | Cases by Store | Store | Vertical bar |
| Average open case age | Open Case Age | Priority | Metric: green under 4 hours, amber 4 to 24, red over 24 |

Decisions:
- The dashboard runs as the dashboard viewer. Case sharing is Private, so each person sees counts for the cases they can see: an agent sees their own, a supervisor sees the team's. A dashboard that ran as the admin would have shown every case to everyone.
- Cases by Machine counts closed cases too. Which machine fails most can't be judged from open cases alone.
- Open cases are filtered with Closed equals False, not by status, so any future closed status is excluded too.
- Machine is a lookup, not master-detail, so a roll-up count on Machine isn't possible. Cases per machine come from a grouped report instead.
- The amber and red thresholds match R5, so a supervisor can see at a glance whether cases are being dealt with in time.

What the reports found:
- Test cases were distorting the counts, for example three routing tests made SCO-01 look like the worst machine. They were deleted.
- The Cases by Store report showed cases with no store. Every checkout case happens in a store, so Store is now required.

The average age is high because the sample cases were created a month ago. It will be meaningful after the sample data import.

![Checkout Health](screenshots/26-dashboard-checkout-health.png)

The same dashboard shows different counts to each person, because it runs as the viewer:

| Supervisor (2 open cases: own and the agent's) | Agent (1 open case: own) |
|---|---|
| ![Supervisor view](screenshots/28-dashboard-supervisor-view.png) | ![Agent view](screenshots/27-dashboard-agent-view.png) |

### Sample data with Data Loader
Data Import Wizard does not support Case, so the sample data was loaded with Data Loader.

| Step | Records | Result |
|---|---|---|
| Insert machines SCO-04 to SCO-08 | 5 | 5 successes, 0 errors |
| Test insert of cases | 5 | 5 successes, 0 errors |
| Insert remaining cases | 95 | 95 successes, 0 errors |
| Export all cases | 108 | Saved as [data/cases_export.csv](data/cases_export.csv) |

Decisions:
- Lookups and record types were loaded by ID. Machine, user and record type IDs were exported first, then used in the case file.
- 5 cases were loaded first to check picklist values, created dates and automation before loading the rest.
- Created dates are spread over two months, so case age and the dashboard look like real use. This needs the "Set Audit Fields upon Record Creation" permission, given through a Data Migration permission set that was removed after the import.
- The file follows the validation rules: every case has a store, self-checkout cases have a machine, payment failures have an error code.
- Only 2 cases are High priority and New, so the 4-hour flow created 2 tasks, not dozens.
- The export uses relationship fields (RecordType.DeveloperName, Owner.Name, Machine__r.Name), so the CSV shows names instead of IDs for the SQL and Power BI analysis. It contains no customer email addresses.

What the import showed:
- The automation also runs on imported records: escalated Device cases moved to the Vendor Repair Queue, and the 2 waiting High priority cases created tasks straight away.
- Closed Date can't be set on import. It becomes the import time, so imported closed cases look as if they took weeks to resolve.
- A few old open cases raised the average open case age a lot. A median would describe normal handling time better than an average.
- Early test cases break rules that were added later. Validation rules only check records when they are saved, so existing data has to be checked separately.

![Machine insert](screenshots/32-dataloader-machine-insert.png)
![Case export](screenshots/33-dataloader-export.png)

## 6. Out of scope

- Fixing the machines themselves (cases record and route the fault; repairs happen elsewhere)
- Integration with the real checkout system (sample data only)

## 7. Build progress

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
- [ ] Dynamics vs Salesforce comparison

## Related

- Dynamics 365 version: [dynamics-checkout-issue-tracker](https://github.com/Yuka-30v/dynamics-checkout-issue-tracker)
