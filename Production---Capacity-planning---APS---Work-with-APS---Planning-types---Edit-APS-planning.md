## 编辑 APS 计划

---

- [[APS 计划视图|Production > Capacity planning > APS > Work with APS > Planning types > Edit APS planning > APS planning views]]

---

Navigation: Production > Capacity Planning > APS > Work with APS > Planning types:
Edit APS planning
No contents entries on this page 
Contents
Here you can define, which work orders, resources and computation methods are available in planning view.
 
 
Tab
Meaning
Master data
Filters and sorting criteria for planning view
Resources
Select resources to be considered in scheduling (set hooklets)
Views
Define Views for graphical display
Calculation types
Define, which calculation types are available. Change the order with drag&drop. Further information see APS Calculation types.
 
Master data
Field
Meaning
Scheduling
Name of scheduling
Description
Description of scheduling, still changeable at this moment
Resource group
If selected, only work orders from this group are displayed
Employee
If selected, only work orders are displayed, containing a resource, which is assigned to the respective employee. See resource master "employee planner "
Start date today+
hmtoggle_plus1	Consider start date
If a number is entered, only work orders are displayed, which have a start date today + the given number of calendar days.
 
Important
This works only, if a start date was entered. Delete the entry to remove the filter.zu löschen.
Delivery date today +
Only work orders with a delivery date within the given period are displayed
Project
Project filter: only work orders related to this project are displayed
hide active
Enable to hide active work orders
hide printed
Enable to hide printed work orders
hide locked
Enable to hide blocked work orders
Exception: planned work orders are displayed in any case
Planned Work orders
Selection:
Hide planned: hide planend work orders
All: show work orders
Only planned: show only planned work orders
Sorting
Sortings can have any name. For the first sorting you can select from a list of templates or enter a SQL-Order-Statement.
 
There are the following standard sortings:
manual sorting = per scenario work order items can be sorted using drag&drop.
planned start = start time of the manufacturing assembly (beas_ftpos.startzeit)
Delivery date = delivery date of the assembly (beas_ftpos.lieferdatum)
Document number = by document number and assembly position number
Project = by project number and start time of the manufacturing assembly
Customer = by customer number and start time of the manufacturing assembly
Item = by item (assembly) and start time of the manufacturing assembly
Priority = by priority ID beas_fthaupt.abgkz
 
For the next two criteria the name and the SQL-Order-Statement is to be entered. Important: no syntax check ! If an invalid value is entered, this leads to error, when opening the planning list. The entered sorting templates are displayed in planning view at the end of the templates list:
Tables beas_ftpos, oitm and beas_fthaupt are available.
Example: beas_fthaupt.auftrag -> sort by order number
 
back to APS planning types
 
 
 
 
---

返回 [[主页|Home]]