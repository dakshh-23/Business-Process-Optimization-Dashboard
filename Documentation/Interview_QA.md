# Interview preparation

**Can you explain this project?**

I built a Business Process Optimization and Efficiency Dashboard in Excel using a synthetic dataset of 50 step records covering 10 process instances. I structured step-level records with timestamps, statuses, owners, departments, costs and SLA targets. Then I calculated completed-step duration, average lead time, cost per task and process instance, throughput, completion rate and SLA compliance. I created an editable dashboard with department, process and owner filters, plus a ranked improvement table. In the example data, 47 of 50 tasks were completed (94.0%). Approval was the longest-duration step and Execution was the largest cost contributor. I proposed targeted workflow improvements and would validate them through a pilot before claiming savings.

**What is the difference between lead time and process duration?**

The recorded duration is the end minus start timestamp for an individual completed step. The dashboard's average lead time is the mean of those step durations, not end-to-end process lead time. Measuring the latter requires case-level start and finish timestamps, including waiting between steps.

**How did you validate the dashboard?**

I checked unique task IDs, timestamps and statuses; reconciled headline formulas to independently computed totals; reopened the workbook and tested the process filter. Live desktop Excel rendering was not tested here.

**Where was AI used?**

AI helped generate synthetic sample records, analyze bottlenecks and draft improvement ideas. The workbook uses transparent Excel formulas and an action library; it does not call an AI service.
