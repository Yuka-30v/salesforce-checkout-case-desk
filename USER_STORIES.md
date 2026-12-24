# User stories: Checkout Case Desk

Each story says who needs something, what they need and why. The acceptance criteria are written as Given / When / Then, so each one can be tested. Where a criterion has already been tested in the org, the Status column says so.

## Summary

| ID | Story | Requirement | Status |
|---|---|---|---|
| US-01 | Log a checkout issue quickly | R1, R2 | Built and tested |
| US-02 | Record the error code and the machine | R4 | Built and tested |
| US-03 | Keep machine names consistent | R1 | Built and tested |
| US-04 | Receive problems reported by email | R3, R6 | Routing built and tested, Email-to-Case planned |
| US-05 | Send unfixable machine faults to the repair company | R3 | Built and tested |
| US-06 | Warn the supervisor about waiting urgent cases | R5 | Built, tested in Debug, live test running |
| US-07 | Agents see only their own cases | R8 | Built and tested |
| US-08 | Supervisors see the whole team's cases | R8 | Built and tested |
| US-09 | See what needs attention at the start of a shift | R1 | Built and tested |
| US-10 | See trends by store, machine and case type | R7 | Planned |

---

### US-01 Log a checkout issue quickly
As a checkout agent, I want to log a checkout issue in under a minute, so that the fault is recorded while the customer is still at the till.

Acceptance criteria:
- Given I create a new case, when I choose Payment, Loyalty or Device, then I only see the fields that apply to that type.
- Given I choose Loyalty, when the form opens, then Payment Method and Error Code are not shown.
- Given I choose Device, when the form opens, then Payment Method is not shown.
- Given I log a case at the till, when I save it, then I stay the owner, because checkout staff resolve their own cases.

### US-02 Record the error code and the machine
As a checkout supervisor, I want every payment failure to have an error code and every self-checkout case to name the machine, so that I can see which faults and which machines cause the most problems.

Acceptance criteria:
- Given the case reason is Payment Failure, when I save without an error code, then I see an error under Error Code.
- Given the case reason is Payment Failure, when I enter an error code such as E 104, then the case saves.
- Given the touchpoint is Self-checkout, when I save without a machine, then I see an error under Machine.
- Given the touchpoint is Staffed till, when I save without a machine, then the case saves.
- Given I create a Loyalty case, when I open the Case Reason list, then Payment Failure is not offered.

### US-03 Keep machine names consistent
As a checkout supervisor, I want staff to pick machines from a fixed list, so that the same machine is never recorded under two names, such as "SCO-1" and "SCO 1".

Acceptance criteria:
- Given a case for Store B, when I search for a machine, then only Store B machines are offered.
- Given I am an agent, when I open a machine record, then I can't edit it.
- Given I am a supervisor, when I open a machine record, then I can edit it.
- Given a machine has cases, when someone tries to delete it, then Salesforce blocks the delete.

### US-04 Receive problems reported by email
As a checkout agent, I want problems that customers report by email to land in a shared queue, so that someone picks them up even though no staff member logged them.

Acceptance criteria:
- Given a case with Case Origin Email, when the assignment rule runs, then the owner becomes the Checkout Desk Queue.
- Given a case in the Checkout Desk Queue, when an agent opens the queue list view, then they can see it, even though case sharing is Private.
- Given an agent accepts a queue case, when the accept is saved, then the agent becomes the owner and the case appears in Desk - My Open Cases.
- Given a case that matches no assignment rule, when the rule runs, then it goes to the Checkout Desk Queue, not to a user nobody watches.
- Given a customer sends an email to the support address, when it arrives, then a case is created and the customer gets an automatic reply. (Planned)

### US-05 Send unfixable machine faults to the repair company
As a checkout supervisor, I want device cases that staff can't fix to come to me automatically, so that I can call the repair company without staff having to find me.

Acceptance criteria:
- Given a Device case, when its status changes to Escalated, then the owner becomes the Vendor Repair Queue.
- Given a Payment or Loyalty case, when its status changes to Escalated, then the owner does not change.
- Given an escalated Device case that a supervisor has taken, when someone edits it again, then the owner stays the supervisor.
- Given a case in the Vendor Repair Queue, when an agent opens it, then they can read it but not edit it.

### US-06 Warn the supervisor about waiting urgent cases
As a checkout supervisor, I want to be told when a high priority case has been waiting for 4 hours, so that urgent problems are not forgotten at busy times.

Acceptance criteria:
- Given a High priority case with status New, when 4 hours have passed since it was opened, then a task is created for the desk supervisor.
- Given a High priority case, when an agent changes the status to Working within 4 hours, then no task is created.
- Given a High priority Device case, when it is escalated within 4 hours, then no task is created, because the supervisor already owns it.
- Given no active user has the Desk Supervisor role, when the 4 hours pass, then the flow ends without an error.

### US-07 Agents see only their own cases
As a checkout agent, I want to see only my own cases, so that my list is short and shows only the work I am responsible for.

Acceptance criteria:
- Given I am an agent, when I open Desk - All Open Cases, then I only see cases I own and cases in queues I belong to.
- Given another agent or a supervisor owns a case, when I look for it, then I can't see it.
- Given I own a case, when I open it, then there is no Delete option.

### US-08 Supervisors see the whole team's cases
As a checkout supervisor, I want to see every case my team owns, so that I can spot problems and balance the work.

Acceptance criteria:
- Given an agent owns a case, when I open Desk - All Open Cases, then I can see it.
- Given I own a case, when an agent opens Desk - All Open Cases, then they can't see it.
- Given I am the support SVP, when I look at queue cases, then I can see them, because the queues grant access using hierarchies.

### US-09 See what needs attention at the start of a shift
As a checkout agent, I want the app's home page to show my open cases and urgent cases, so that I know what to do first without searching.

Acceptance criteria:
- Given I open the Checkout Case Desk app, when the home page loads, then I see Desk - My Open Cases and Desk - High Priority Open.
- Given a case has been open for more than 30 days, when I open Desk - My Open Cases, then it is still listed.
- Given a case is Escalated, when I open the open case lists, then it is listed, because Escalated is not a closed status.
- Given a case is Closed, when I open the open case lists, then it is not listed.

### US-10 See trends by store, machine and case type
As a store manager, I want a dashboard of open cases by type, case age, cases by store and cases by machine, so that I can decide which machines to replace and where to add staff.

Acceptance criteria (planned):
- Given cases exist for several machines, when I open the Checkout Health dashboard, then I see the number of cases per machine.
- Given cases are open, when I open the dashboard, then I see the average age of open cases.
- Given I open a dashboard chart, when I click a bar, then I see the cases behind it.
