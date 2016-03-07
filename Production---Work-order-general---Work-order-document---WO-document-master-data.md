## 生产工单文件主数据

---

- [[状态|Production > Work order general > Work order document > WO document master data > Status]]

---

Navigation: Production > Work order general > Work order document:
WO document master data
No contents entries on this page 
Contents
Work order document
         Master data
         Project
         Attachments
         Settings
 
Field
Meaning
Customer
Produced for customer...
Principally, all customer production orders should either be created through Sales order to production or through the MRP run.
In the case of a work order without a customer reference, the value as per Setup Wizard - Production - Create - Default Name is entered here.
Name, Street .. Country
Customer address taken from master data
Priority
Priority of the work order. It has precedence over a possible priority in the Item Master. +Sorting and filtering according to priority can be done in the tab ASSEMBLIES. For more see Priorities.
Project
Reference to a project. Only active, valid and not blocked projects can be selected.
Note: If other project references are entered at assembly level, these have a higher priority.
Information
Any text information
Status
hmtoggle_plus1	Manually selectable status
Status serves only for information purpose, is displayed in several lists. Use the icon on the right to manage statuses. See Status
(beas9.0-004-042-000)
Automatic scheduling
Active: Work order is automatically scheduled and can be planned in APS
Deactivated: Work order is not scheduled and cannot be planned in APS. Date information can be entered manually and is neither deleted nor changed by the program.
planned
hmtoggle_plus1	If this status is in place, the work order is considered planned.
The setup wizard can be configured so that planned work orders can no longer be rescheduled if they are changed. Rules can be defined in APS to ensure that planned work orders cannot be changed or recalculated.
 
Work flow "planned":
Create work order - unplanned, backwards scheduling
APS - detailed planning is performed and is set to planned
Planned work orders are no longer changed in APS.
Only one "Clear backlogs" calculation is permitted.
Block
Active: Once created, the work order is initially blocked, is not available in APS, is not taken into account by the MRP run and can be logged neither in nor out .
Deactivated: Work order is fully available
Print
Active: Word order was printed
Closed
If active, the work order is closed.
Delivery Date
Delivery date of the work order. In case of a call up from a sales order, a certain number of work days are subtracted from the delivery date of the production order, corresponding to the options, and this is entered as the delivery date.
Start Time
If work order is scheduled, the automatically calculated start time is displayed there. A change in the start time has no influence on the calculation.
If the work order is not scheduled automatically, the planned start time can be entered here.
End time
If work order is scheduled, the automatically calculated completion time is displayed there. A change in the time has no effect on the calculation.
If the work order date is not scheduled automatically, the planned start time can be entered here.
Last message
When did the last time receipt take place via FDC
UDF1 ...4
Any four additional fields can be activated

---

返回 [[主页|Home]]
