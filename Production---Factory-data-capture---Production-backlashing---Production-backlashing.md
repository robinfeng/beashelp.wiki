## 生产反冲

---

Navigation: Production > Factory Data Capture > Production backflushing:
Production Backflushing
No contents entries on this page 
Contents
This window can be accessed from the menu as well as from the terminal.
Field
Meaning
Routing Card No
Drop down selection. Displayed:  routing card no, bar code, order, item, item description, customer name
Work order
Work order
Customer name
Customer name
Item
Item
I-Version
Item version (with activated item version control)
Description
Free Text
Drawing number
Drawing number
Planned Qty
Planned Qty from work order. Display in warehouse units
As yet
Confirmed until now. Entry in warehouse units.
Total Qty
Total reported qty of the current time receipt
Yield portion
Yield portion of the total reported qty
Issue from warehouse
hmtoggle_plus1	From which warehouse to issue
 
This field is only displayed if activated in Configuration wizard - Production - production backflushing - Warehouse selection for issue
 
If active, this warehouse will be used for issue. This has a higher priority than the default warehouse in BOM.
 
Receipt to warehouse
hmtoggle_plus1	Receipt the assembly to which warehouse
 
This field is only displayed if activated in Configuration wizard - Production - production backflushing - Warehouse selection for issue
 
By default, the assembly is posted to the warehouse, given in work order item
 
NOTE:
Changing this warehouse with warehouse depending account determination active can lead to differences on the WIP account.
Date of entry
Chose a valuation date. Important: If a work order time receipt is edited subsequently or canceled, the revaluation or cancellation of the linked journal entries is performed at the new valuation date.
 
hmtoggle_plus1	Label - Printing
 
If a report is stored, automatically the button "Label" is displayed, as soon as work order was selected or posted. Always the information of the last posting is printed.
There is no default report.
 
Setup:
1. Create report
2. Store the report in this screen in the macro
3. Close window and re-open
4. Printing is available now
 
Available variables
<docentry> = docentry from last document from table OIGE.DocEntry
<docnum>  = Document number OIGE.DocNum
 
Compatibility:
Until beas9.0 Patch3 the button "Label" was displayed always and the report "Box label" was printed. If it was not existing, no label was printed.To enable printing, setup this report as described above.
 
See Macro
 
 
 
back to Production backflushing