# Data dictionary

Each of the 50 rows is one assigned workflow step. Ten process instances have five steps apiece. All costs are synthetic USD and dates are synthetic November 2026.

| Field | Definition |
|---|---|
| Task_ID | Unique assigned step identifier |
| Process_ID | Identifier grouping the five steps of one process instance |
| Date | Date the process instance was logged; basis of weekly aggregation |
| Process | Process type (Order Fulfillment or Inventory Check) |
| Department | Department performing the step |
| Step | Workflow stage |
| Start_Time | Start timestamp; blank when pending |
| End_Time | Completion timestamp; blank when pending or in progress |
| Cost | Recorded cost for the assigned step in USD |
| Status | Completed, In Progress, or Pending |
| Owner | Fictional task owner |
| SLA_Minutes | Illustrative target step duration |
| Duration_Minutes | Excel-calculated elapsed minutes for valid completed steps only |
| On_Time_Flag | 1 when completed duration is at or below target; 0 otherwise; blank for incomplete records |
| Filter_Match | 1 if the row matches the selected dashboard filters; otherwise 0 |
| Data_Check | Excel-calculated record validation status |

The last four fields are derived in the editable workbook and not duplicated in the source CSV.
