## 排程

---

Navigation: MRP > MRP Wizard > Planning scenarios:
Scheduling
No contents entries on this page 
Contents
Set up computation scenarios. You can create an arbitrary number of scenarios with various criteria.
The current scenario shown in the title bar of the window. For this you can schedule.
 
Field
Meaning
Scenario
Definite number for this planning
Description
Long expression for this planning
Forecast
Any number of individual forecasts can be included in the calculation
See
Configuration wizard - Forecast
Forecast (SAP)
Planning scenarios - Detail - Forecast
MPS
MPS
Select from one or more forecasts in which the MPS planning is provided.
Note: The column "summation" refers only to usual forecasts, not to MPS forecasts.
Summary
The forecasts can independently of their definition be summarized to monthly values.
Order recommendation by
hmtoggle_plus1	Display order recommendations by period (selection)
Per Week, 2 Weeks, Month, manually
Selecting "manually" you can specify:
Calendar days: for which period
Important: counted from end of preceding period, 0:00
For first period: 1900/1/1 until today + number of indicated days
The last period: cannot be specified, because it is always used 2099/1/1 as end.
For title, indicate what to be displayed in order recommendation report. Placeholders are allowed.
YY = Year 2 digits
MM = Month 2 digits
DD = Day 2 digits
CC = Calendar week 2 digits
Example: YY/CC 15/30 for calendar week 30 in year 2015
 
 
Filter Definition
Limitation (affects only the display of results)
With the filter definition you can set up, for which items to store results. All peggings are calculated, because as an item outside this definition may cause a requirement within this definition.
For large amounts of data the calculation time can be reduced nevertheless, if the range is limited.
 
In the order recommendation report items are displayed according to filter settings.
Field
Meaning
Delivery date until
Customer orders, production orders, purchase orders, forecasts are taken into account until given date. For that the planning must not be permanently revised,  the number of working days also can be indicated, e.g. the next 60 working days.
 
Important:
If a main pegging is not taken into account due to the date, the requisites dependent on it also are not calculated even if due to the lead time the order date or the need date of these requisites would fall within the period of computation.
Work order
Display only item needed for the selected work order
Branch
Used branch of this scenario
 
 
Item (from/to)
Narrow by item number
Item group
Narrow by item group
Material group
Narrow by material group
Item properties
Narrow by item properties
Clerk
Limit to person in charge
Sales item
Selection Yes/No/All
Yes = only items, which are marked as purchase items
No = only items, which are not marked as purchase items
All = the ID "purchase item" is ignored
Purchase item
Selection Yes/No/All
Yes = only items, which are marked as sales items
No = only items, which are not marked as sales items
All = the ID "sales item" is ignored
only with pegging
If active:
only items are displayed which have a pegging or a planned receipt.
Default: disabled - all items according to settings are displayed in MRP
 
Note
If there are very much items in the data base, it is recommended to disable this option. Otherwise the computation may take very long.
 
Server
Last calculation
Time of the last calculation
Calculate automatically
The MRP is calculated automatically by the server at activation. Further information see "calculate automatically"
 
back to planning scenarios
 
 
 
 
 
 