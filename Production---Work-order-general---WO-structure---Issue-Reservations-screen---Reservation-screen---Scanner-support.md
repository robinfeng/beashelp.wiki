## 支持扫描器

---

Navigation: Production > Work order general > WO structure > Issue / Reservations screen > Reservation screen:
Scanner support
No contents entries on this page 
Contents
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

---

返回 [[主页|Home]]