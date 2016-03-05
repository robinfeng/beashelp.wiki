## 序列号

---

Navigation: Inventory > Item master > Master Data tab:
Series
No contents entries on this page 
Contents
The "Batch" tab is only visible for serial number related items.
 
Field
Description
Serial number
hmtoggle_plus1	Set up determination of serial number
hmtoggle_plus1	Automatic
Serial number is generated automatically at Goods receipt and Production - Post in assembly and in other functions.
 
This is necessary, if working with automatic serial number reservation.
See Serial number reservation
 
For automatic generation the generation template needs to be defined in Configuration wizard
See
Configuration wizard - Serial numbers
Configuration wizard - goods receipt
 
(oitm.u_batchroh='N')
 
hmtoggle_plus1	Manually
Serial numbers are defined manually
Automatic serial number reservation is not possible.
 
(oitm.u_batchroh='N')
 
Default: manually (oitm.u_batchroh='M' or NULL)
 
See:
post-in manually - Quantity
 
Configuration wizard - Serial number reservation
Batch generation
 
Shelf Life in Days
If a receipt is performed via Production or a quality control release is performed, the shelf life date is reset from release. Counted from production date, if empty then from today
If a manufacturing date is entered in the goods receipt screen, the date of expiry is calculated automatically. ( calendar days of shelf life are added to manufacturing date)
 
back to item master

---

返回 [[主页|Home]]