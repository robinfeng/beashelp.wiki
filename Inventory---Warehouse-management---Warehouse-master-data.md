## 仓库主数据

---

- [[编辑仓库主数据|Inventory > Warehouse management>  Warehouse master data > Edit warehouse master data]]
- [[仓库区域|Inventory > Warehouse management>  Warehouse master data > Warehouse area]]

---

Navigation: Inventory > Warehouse Management:
Warehouse master data
No contents entries on this page 
Contents
General warehouse settings. Via window settings additional columns are available. The list is dynamically adjustable, templates are supported.
The correct setup of the master data is an essential prerequisite for the successful and efficient use of beas.
 
Field
Meaning
Warehouse
Warehouse ID
Description
Warehouse name
Type
Warehouse type
Supplier
Supplier ID
Name
Supplier name
Bin location management
Checked, if warehouse has bin locations. Bin location management can be activated at any time, also subsequently for existing warehouses. If there is existing stock, the fields „warehouse area“ and „bin“ are displayed. Entry is mandatory. After saving, the warehouse area and the bin are created and the complete stock is posted to this bin.
Afterwards, using the inventory function, the allocation of stock to bins can be corrected. In this case, no goods movements occur, that why no postings and no posting documents are created.
Deactivate bin location management: Bin location management can at any time be deactivated. (Use right click) In case of existing stock, it is set to 0. Bin location definitions are preserved.
Relevant for Scheduling
If active, this warehouse will be considered in MRP
Reservation, Allocation
If active, this warehouse will be considered for reservation and allocation
Production outflow
If active, this warehouse is available for issuing functions in production (see Edit warehouse master data)
Production inflow
Default setting No: any warehouse can serve as receipt warehouse     (settings in item apply)
Yes: exclusively this warehouse is defined as receipt warehouse
Third party deal
If active, this warehouse will be used for third party deals
Address Street
Warehouse address
Blocked
Checked, if blocked.
Address City
Warehouse address
 
Select a warehouse click "Edit" to edit warehouse areas.
 
Right click menu
Function
Meaning
Open
Open bin location entry to edit (same with button "Edit"
Window settings
Open window settings
Close all open documents
All open documents are closed WITHOUT assignment to bin locations. After that, it is imperative to correct the bin allocations with the repair program. The start of this operation is logged.
Automatic corrections (see features below) can be started only after all open documents have been posted. If this is not possible because of errors, the accumulators must be repaired first.
System check
Restore stock based on goods movements protocol (after crash or when differences in bin location tables arise)
Open documents
Display of open documents
Repair accumulators
This action is performed automatically after a manual correction of the stocks. The accumulators may be flawed due to other influences. For example, the error message "stock is not sufficient"could be issued, even though stock is available. In this case, the repair can be done right here.
 
Buttons
Function
Meaning
Edit
Edit warehouse master data : Settings for bin locations, reservation and production
Extended
Open SAP Business One warehouse master
 
 
back to bin location management

---

返回 [[主页|Home]]