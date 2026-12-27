# Support KPIs: Checkout Case Desk

Five measures for how well checkout issues are handled. For each one: what it measures, why it matters, how it is calculated, where it can be seen in Salesforce, and whether the current data can produce it.

The targets are proposals. They need to be agreed with the store manager before they are used to judge anyone's work.

## Summary

| KPI | What it shows | Proposed target | Available now? |
|---|---|---|---|
| Open case backlog | How much unresolved work there is | Fewer than 10 open cases | Yes |
| Average resolution time | How long issues take to fix | Under 24 hours, excluding vendor repairs | Yes |
| First response time | How long a case waits before someone takes it | Under 4 hours | No, needs a new field |
| Cases per machine | Which machines fail most | No single machine with more than 25% of cases in a month | Yes |
| Repeat issues | Whether fixes last | No machine with the same type of issue 3 times in 7 days | Partly |

---

## 1. Open case backlog

**What it measures:** the number of cases that are not yet closed.

**Why it matters:** if the backlog keeps growing, either there are not enough staff on the desk or the same faults keep coming back. A sudden jump on one day often means a machine has broken down.

**Calculation:** count of cases where Closed = False.

**In Salesforce:** the Open cases by type chart on the Checkout Health dashboard (report: Open Cases by Type).

**Available now:** yes.

**Note:** the dashboard runs as the viewer, so an agent sees their own backlog and a supervisor sees the team's.

## 2. Average resolution time

**What it measures:** the average time from opening a case to closing it.

**Why it matters:** it shows whether customers' problems are fixed quickly. A rising average is an early sign of a staffing or process problem.

**Calculation:** average of Age, in hours, for cases where Closed = True. For a closed case, Age is the time between Date/Time Opened and Date/Time Closed.

**In Salesforce:** a new report like Open Case Age, filtered to Closed = True, grouped by Case Record Type, with Age summarised as an average.

**Available now:** yes. The report has not been built yet.

**Note:** device cases sent to the repair company can take days and would hide how fast the desk itself works. Report them separately: either group by Case Record Type, or exclude cases that were ever owned by the Vendor Repair Queue.

## 3. First response time

**What it measures:** the time from opening a case to the first action by a staff member: accepting it from the queue or changing its status from New.

**Why it matters:** a customer who emailed wants to know someone is dealing with it. R5 already treats 4 hours without action as a problem for high priority cases.

**Calculation:** First Response At minus Date/Time Opened, in hours, averaged.

**In Salesforce:** not possible yet. Nothing records when a case was first accepted or moved out of New.

**What is needed:** a Date/Time field, First Response At, filled by a record-triggered flow the first time the status leaves New or the owner changes from a queue to a user. The flow only sets the field if it is still empty, so later changes don't overwrite it.

**Available now:** no.

## 4. Cases per machine

**What it measures:** the number of cases linked to each self-checkout machine, open and closed.

**Why it matters:** it shows which machines cause the most problems, which supports decisions about repair contracts and replacing machines.

**Calculation:** count of cases grouped by Machine, for a chosen period (for example, the last 30 days).

**In Salesforce:** the Cases by machine chart on the Checkout Health dashboard (report: Cases by Machine), sorted highest first.

**Available now:** yes.

**Note:** this KPI is only reliable because Machine is a lookup and a self-checkout case must name a machine. Machine names typed as free text would split one machine across several spellings.

## 5. Repeat issues

**What it measures:** how often the same machine has the same type of issue again within a short time.

**Why it matters:** a fault that comes back within days was not really fixed. It can point to a workaround being used instead of a repair.

**Calculation:** for each machine and case record type, the number of cases opened in the last 7 days. Three or more is a repeat issue.

**In Salesforce:** a report filtered to Date/Time Opened in the last 7 days, grouped by Machine and then by Case Record Type. Groups with 3 or more cases are repeats.

**Available now:** partly. The report can show the counts, but someone has to read them. Flagging repeats automatically would need a formula or a flow, or analysis outside Salesforce.

**Note:** this KPI will be calculated in SQL and Power BI later in the project, using the exported case data.

---

## Data gaps found while defining the KPIs

| Gap | Effect | Fix |
|---|---|---|
| No record of when a case is first picked up | First response time can't be measured | Add First Response At and a flow to fill it |
| Emailed cases often have no machine | They drop out of Cases per machine and Repeat issues | Agent identifies the machine before setting the touchpoint |
| Sample data is a month old | Age-based KPIs look much worse than they would in real use | Import sample cases with realistic dates (week 5) |
| Closed Date can't be set on import | Imported closed cases look as if they took weeks to resolve, so average resolution time is not meaningful for the sample data | Measure resolution time on cases closed in the app, or add resolved dates in the exported data for the SQL and Power BI analysis |
| Sample data is a month old | Age-based KPIs look much worse than they would in real use | Done: 100 sample cases imported with created dates spread over two months |
| A few very old open cases | They pull the average open case age up, so the dashboard shows red even when most cases are recent | Report the median as well as the average in the SQL and Power BI analysis |
