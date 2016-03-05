## 批次计算概览

---

- [[编辑批次计算|Inventory > Inventory transactions > Batch calculation (recalculation) > Batch calculation overview > Edit batch calculation]]
- [[批次计算结果|Inventory > Inventory transactions > Batch calculation (recalculation) > Batch calculation overview > Batch calculation results]]

---

Navigation: Inventory > Inventory transactions > Batch calculation (precalculation):
Batch calculation overview
No contents entries on this page 
Contents
All batch calculations are displayed in this overview list. All errors occurring during a calculation are logged, the respective calculations are marked. The protocol can be deleted using the right click  function "reset status".
 
 
Column
Meaning
Number
unique number of batch calculation definition
...
Icon: a red stop sign with a hand means, there were errors in the last calculation, a protocol entry was created
Description
Description of the calculation
Type
Type of calculation
Status
Current Status: Red, if calculation is performed at the moment. The currently calculated item is displayed, OK if the calculation was completed, Cancel if it was aborted
 
hmtoggle_plus1        Possible error
DI-API-Error
Probleme with the initialization of Data-API
beas requires DI-API to enter prices. The SAP Business One user logs on, who was entered in Configuration wizard - System.
In this error case the DI-API could not be initialized due a wrong password, missing authorizations of the user or for other reasons (see Self help)
 
Measures:
Check error log (see Protocol)
Batch-calculation - activate "not as service"and re-start. View "last messages"


 
Remark
Free text
Last calculation
Date of the last calculation
For item view
If active, the result if this calculation is displayed in item master - calculation.
For standard costs
If active, this batch calculation is used for valuation of standard costs.
Item from
Considered items
Item to
Considered items
Single level
When enabled, only the first level of the calculation is computed. Sub-assemblies are not broken down, phantom assemblies are broken down.
Price list
If active, results are transferred to price list
Calculation price
Calculation price is filled and will be displayed in item master - calculation - calculation price
Schema
Name of calculation schema
Purchase parts
Hooklet, if purchase parts are also calculated
Schema purchase parts
Calculation schema for purchase parts
automaticcalc
ID for automatic calculation
Material group
Material group of the item to be calculated
 
As in work order structure view, there a red icon is displayed in case of a protocol entry
 
Button
Button
Description
Edit
Open the selected calculation for editing
End
Close screen
New
Create a new calculation
Delete
Delete the selected calculation
Result
Display results of the calculation
Calculate
Start computation. Button is hidden when computation is running.
Cancel
Only displayed while computation is running, use to cancel computation, no matter on which PC it is running.
 
 
Right click menu
Same functions as buttons.
Additionally: reset status: The calculation status is reset, the error log is deleted. Use, in case of many errors, or if the calculation was aborted using task manager.
 
 
back to Batch calculation introduction

---

返回 [[主页|Home]]