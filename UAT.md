# User acceptance testing: Checkout Case Desk

Each test checks one acceptance criterion from [USER_STORIES.md](USER_STORIES.md). Tests were run in the Developer Edition org as the user named in the Tester column, using Login As for the test users.

**Tester roles:** Agent = Test Agent (Desk Agent role), Supervisor = Test Supervisor (Desk Supervisor role), Admin = Yuka Gega (System Administrator).

## Summary

| User story | Tests | Pass | Fail | Not run |
|---|---|---|---|---|
| US-01 Log a checkout issue quickly | 4 | 4 | 0 | 0 |
| US-02 Record the error code and the machine | 6 | 6 | 0 | 0 |
| US-03 Keep machine names consistent | 4 | 4 | 0 | 0 |
| US-04 Receive problems reported by email | 6 | 6 | 0 | 0 |
| US-05 Send unfixable machine faults to the repair company | 4 | 4 | 0 | 0 |
| US-06 Warn the supervisor about waiting urgent cases | 5 | 4 | 0 | 1 |
| US-07 Agents see only their own cases | 3 | 3 | 0 | 0 |
| US-08 Supervisors see the whole team's cases | 3 | 2 | 0 | 1 |
| US-09 See what needs attention at the start of a shift | 4 | 4 | 0 | 0 |
| US-10 See trends by store, machine and case type | 4 | 4 | 0 | 0 |
| Sample data import | 3 | 3 | 0 | 0 |
| **Total** | **46** | **44** | **0** | **2** |

---

## US-01 Log a checkout issue quickly

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-01 | Agent | New case, choose Payment | Form shows Payment Method and Error Code | Pass |
| UAT-02 | Agent | New case, choose Loyalty | Payment Method and Error Code are not shown | Pass |
| UAT-03 | Agent | New case, choose Device | Payment Method is not shown, Error Code is shown | Pass |
| UAT-04 | Admin | Create an in-store case without running the assignment rule | Owner stays the person who logged it | Pass |

## US-02 Record the error code and the machine

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-05 | Agent | Payment case, Case Reason Payment Failure, no Error Code, save | Error under Error Code, case not saved | Pass |
| UAT-06 | Agent | Same, with Error Code E 104 | Case saves | Pass |
| UAT-07 | Agent | Touchpoint Self-checkout, no Machine, save | Error under Machine, case not saved | Pass |
| UAT-08 | Agent | Touchpoint Staffed till, no Machine, save | Case saves | Pass |
| UAT-09 | Agent | New Loyalty case, open the Case Reason list | Payment Failure is not offered | Pass |
| UAT-10 | Agent | In-store case with no Store, save | Error under Store, case not saved | Pass |

UAT-10: an in-store case with no store is blocked:

![Store required](screenshots/34-uat-store-required.png)

## US-03 Keep machine names consistent

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-11 | Admin | Case for Store B, search for SCO-01 (a Store A machine) | SCO-01 is not offered | Pass |
| UAT-12 | Agent | Open a machine record | No Edit button | Pass |
| UAT-13 | Supervisor | Open a machine record | Can edit | Pass |
| UAT-14 | Admin | Try to delete SCO-07, which has 2 cases | Delete is blocked, the message lists the related cases | Pass |

UAT-14: a machine with cases can't be deleted:

![Machine delete blocked](screenshots/35-uat-machine-delete-blocked.png)

## US-04 Receive problems reported by email

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-15 | Customer (email) | Email the support address | Case created with Case Origin Email, subject and body copied | Pass |
| UAT-16 | Customer (email) | Same email | Auto-reply with the case number | Pass |
| UAT-17 | Admin | Check the emailed case | Owner is the Checkout Desk Queue, case saved without a store | Pass |
| UAT-18 | Agent | Open the Checkout Desk Queue list view | Emailed case is visible | Pass |
| UAT-19 | Agent | Accept the case | Owner becomes Test Agent, case moves to Desk - My Open Cases | Pass |
| UAT-20 | Admin | Save an in-store case with the assignment rule run | No rule matches, case goes to the Checkout Desk Queue (Default Case Owner) | Pass |

## US-05 Send unfixable machine faults to the repair company

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-21 | Admin | Device case New, then change Status to Escalated | Owner becomes Vendor Repair Queue | Pass |
| UAT-22 | Admin | Payment case changed to Escalated | Owner does not change | Pass |
| UAT-23 | Admin | Escalated Device case given to Test Supervisor, then edited | Owner stays Test Supervisor | Pass |
| UAT-24 | Agent | Open a Vendor Repair Queue case and try to edit it | Can read it, save is blocked | Pass |

## US-06 Warn the supervisor about waiting urgent cases

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-25 | Admin | High, New case left for 4 hours | Task for Test Supervisor | Pass |
| UAT-26 | Admin | High, New case changed to Working within 4 hours | No task | Pass |
| UAT-27 | Admin | High Device case escalated within 4 hours | No task | Pass |
| UAT-28 | Admin | Case opened more than 4 hours ago raised to High | Task created straight away | Pass |
| UAT-29 | Admin | Run the 4-hour path when no active user has the Desk Supervisor role | Flow ends without an error, no task | Not run |

## US-07 Agents see only their own cases

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-30 | Agent | Open Desk - All Open Cases | Only the agent's own cases | Pass |
| UAT-31 | Agent | After the supervisor creates a case, open the list again | Supervisor's case is not visible | Pass |
| UAT-32 | Agent | Open an own case | No Delete option | Pass |

## US-08 Supervisors see the whole team's cases

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-33 | Supervisor | Open Desk - All Open Cases | Own cases and the agent's cases | Pass |
| UAT-34 | Supervisor | Open the High Priority Open list | Includes the agent's High cases | Pass |
| UAT-35 | SVP | Open a queue-owned case | Visible through the role hierarchy | Not run (no SVP test user) |

## US-09 See what needs attention at the start of a shift

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-36 | Agent | Open the Checkout Case Desk app | Home shows Checkout Desk Queue, Desk - My Open Cases, Desk - High Priority Open | Pass |
| UAT-37 | Admin | Check the Desk - My Open Cases filters | No date filter, so cases older than 30 days stay listed | Pass |
| UAT-38 | Admin | Open Desk - All Open Cases | Escalated cases are listed | Pass |
| UAT-39 | Admin | Close a test case, open the list again | Closed case is not listed | Pass |

## US-10 See trends by store, machine and case type

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-40 | Admin | Open Checkout Health | All open cases counted | Pass |
| UAT-41 | Supervisor | Open Checkout Health | Only the team's cases counted | Pass |
| UAT-42 | Agent | Open Checkout Health | Only the agent's own cases counted | Pass |
| UAT-43 | Admin | Check the machine chart and the age metric | Machines sorted highest first, age shown red above 24 hours | Pass |

## Sample data import

| ID | Tester | Steps | Expected | Result |
|---|---|---|---|---|
| UAT-44 | Admin | Insert 5 machines and 100 cases with Data Loader | 0 errors | Pass |
| UAT-45 | Admin | Open an imported case | Date/Time Opened is the past date from the file | Pass |
| UAT-46 | Admin | Check imported escalated Device cases | Owner is Vendor Repair Queue (flow ran on import) | Pass |

---

## Defects found during testing

| Found in | Defect | Fix | Retest |
|---|---|---|---|
| Flow debug | Role ID filter held the text of the element name instead of a reference | Fixed in flow version 2 | Pass |
| List views | Desk - My Open Cases had a default "last 30 days" filter | Filter removed | Pass |
| Support Settings | Default Case Owner was a system user nobody logs in as | Changed to the Checkout Desk Queue | Pass |
| Reports | Cases could be saved with no store | Store required by validation rule, except emailed cases | Pass (UAT-10) |
| Email-to-Case | A required Store field would have blocked emailed cases | Changed from a required field to a validation rule | Pass |
| UAT-14 screen check | Machine record showed New Contact and New Opportunity buttons that do not apply to machines | Machine layout actions reduced to Edit | Pass |
