## 库存相关页签

---

Navigation: Production > Sales order to work order:
Storage-related tab
No contents entries on this page 
Contents
All customer orders and advance invoice are displayed, which include an order related assembly.
See Item - breakdown
 
Note
Usually, for storage related customer orders the order recommendation report is used, because this provides a view on orders - not on stock.
 
 
Field description
 
Field
Description
UoM
Unit of measurement
Sales Order
Number of sales order
Origin
Preceding document
Row
Row of sales order
Date
Date of sales order
Quantity
Order quantity - not yet delivered
Item
Item number
Description
Item description
Delivery date
Delivery date from sales order
Desired delivery date
Desired delivery date (field rdr1.U_beas_requestdel)
Delivery confirmed
yes or no ? (field rdr1.U_beas_delconfirm)
Released for production
Released for production? (field rdr1.U_beas_delconfirm)
Released
Customer order released for delivery ? (field rdr1.U_beas_delconfirm)
Customer reference no
optional, if existing
Project
if existing
Customer
Customer name
Drawing number
if existing
Clerk
Person in charge "owner"
Ordered
already ordered?
Sales order quantity
current quantity in open sales orders (SAP-B1 reservation system, field oitm.iscommited)
Release production
Confirmation of delivery date from production (field rdr1.U_beas_requestdel)
 
 
 
Additional field description
Field
Description
Balance
Balance of in and outflow
Order Quantity
Order quantity
Remaining Qty.
How much is left
Inventory
Inventory stock
Total sales Order
Total qty of this sales order
Production
How much is in currently production
Minimum Inventory
Minimum inventory
Lead T.
Replenishment time
Match Code
Match code
Raw Material
Which raw material
DIN
German industry standard code
 
 
Functions
Function
Meaning
End
Closes the window "Customer order for work order"
Create Work Order
A separate work order is generated for each customer order line
WO Summary
A single work order is generated for all selected customer order lines.
Edit Work Order
Allows the customer order to be edited
Pre-assign
hmtoggle_plus1	Open sales order quantity is pre-assigned as planned quantity
The open sales order quantity is pre-assigned as planned quantity.
As open quantity counts the quantity not yet delivered.
There is no order related production. That why, work orders are not linked to sales orders.
 
Note: because it is not order related, it may happen, that too much is produced.
(beas9.0-004-048-000)
 
 
hmtoggle_plus1	Notes on Templates
 
In the list sales orders (ORDR,RDR1) and advance invoices (OINV,INV1) are displayed. 6 available fields are considered only for sales orders. For sorting and filtering, please use "UNION ALL". Use sorting or filtering only on data window level.
 
 
 
back to sales order to work order
 
---

返回 [[主页|Home]]