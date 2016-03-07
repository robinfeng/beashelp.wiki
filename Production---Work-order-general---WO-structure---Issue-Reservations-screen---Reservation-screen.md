## 预留界面

---

- [[扩展规则|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Extended rules]]
- [[图标|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Icons]]
- [[预留界面需求列表|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Res. screen requirement list]]
- [[库存列表|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Inventory list]]
- [[已选物料|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Selected material]]
- [[支持扫描器|Production > Work order general > WO structure > Issue Reservations screen > Reservation screen > Scanner support]]

---

Navigation: Production > Work order general > WO structure > Issue / Reservations screen:
Reservation screen
No contents entries on this page 
Contents
Standard-selection screen for reservations. For process description please see: Reservation system
 
Upper area:  Requirement list. Only items with current requirement (not yet posted) are displayed. Which items are included, is also depending on extended warehouse settings
 
 
Left: stock down to batch, serial number and bin level. This list is sorted by priority:
•	1. Reserved goods for this order line
•	2. Supply warehouse
•	3. Standard warehouse
•	4. Other warehouses. Within this, batches are sorted by withdrawal rule according to configuration wizard.
 
Right: selected inventory for reservation
 
 
Screen structure
Header
Functions in header
Requirement list
 
Inventory list
 
selected material
 
 
hmtoggle_plus1	Scanner support
The active field is always the entry field in the lowest line. This can be used for registration via scanner. There are two settings:
Production - Material posting - Backflushing - Material posting with scanner
 
Active:
A matching batch or serial number is searched. If an entry is found, it will be used and the required quantity is accepted. If no entry is found, an error message is issued: no entry found.
If the entry is blocked, (batch status, blocked bin location) the entry is not accepted, a message is issued.
 
Inactive:
beas searches for the following entries: Batch number: field is selected, the cursor is set to quantity field
Serial number: quantity is accepted immediately
Item: entry selected, cursor is set to quantity field
 
If no matching entry was found and the entry is numeric, the current entry is accepted including the quantity.
Error messages are issued in no case.
 
See
Configuration wizard - Material posting with scanner
Reservation
Material issue
Allocation
External operation Allocation
External operation issue
 
beas9.0-000-003-006, beas9.0-000-002-024, fert_scanbatchqty (J)
 
 
Functions in upper ribbon:
Button
Meaning
Pre-allocate
All entries, marked in the upper list, are pre-allocated automatically following the priorities:
 
1. Reserved goods (not in reservation process)
2. Allocation warehouse  (see Allocation screen)
3. Default warehouse as per BOM or standard warehouse of the item
4. Other warehouses
 
Within this, batches and serial numbers are sorted by withdrawal rule according to configuration wizard.
See: Configuration wizard
 
Items which are not batch or serial number related, will be pre-allocated only, if in Item master the issue method was set to "automatic" See Item master - Issue method
 
Note: Allocation warehouse is set up per work station. see Allocation screen
 
hmtoggle_plus1	Extended rules
Pre-allocate all
All entries are marked and then reserved
Delete reservations
All reservations are deleted
 
 
 
Fields right to the buttons at the top
Only some fields explained in the table below are displayed, depending on the work flow.
Field
Meaning
Allocation warehouse
Allocation warehouse. Setting is saved per work station. Note: this has no effect on the reservation and issue screen. see Reservation screen, Material posting
 
 
 
 
Right click menu
Item
Meaning
Reservation list
Open the reservation list
Reservation delete
Delete existing reservations
Filter: all
Lines which have been posted are also displayed.
Filter: only requirement
Standard view. Only lines which have not been posted are displayed.
New purchase request
For the current row a purchase is created
See Purchase request
beas9.0-000-0001-004
Purchase request
Open the purchase request screen
See Purchase request
beas9.0-000-0001-004
 
 
 
Buttons below
Button
Meaning
Reservation list
Open the reservation list
Inventory history
Open inventory history for the selected item
 
 
back to work order general
 
 
---

返回 [[主页|Home]]
