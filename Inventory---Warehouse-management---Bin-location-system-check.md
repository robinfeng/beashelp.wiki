## 库位系统检查

---

Navigation: Inventory > Warehouse Management:
Bin location system check
No contents entries on this page 
Contents
After a crash of the system or in case of differences in bin location tables via „System Check“ bin location stock can be restored based on the goods movement protocol.
The system check program analyses and repairs inventory based on bin transactions (beas_whsbinjournal). First, the journal is checked for negative entries and if necessary, counter entries are created, setting the balance to 0.
 
The following is checked
- Status and quantities in „open documents“
- Stock on bins
- All empty entries are deleted
- General clean up of bin location tables
 
All corrections are logged in the beas protocol. After running the system check it is recommended to:
 
- view the protocol
- bin location: process open documents
- bin location master data – right click – correction: check the differences and correct them if necessary.
 
A system check is only required, if after the processing of open documents still differences occur between SBO stock and BEAS bin stock. Before starting the check, keep only these documents open, which cannot be processed due to stock differences.
 
back to master data
 
back to bin location management

---

返回 [[主页|Home]]