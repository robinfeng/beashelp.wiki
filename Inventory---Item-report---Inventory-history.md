## 库存历史信息

---

- [[日记账|Inventory > Item report > Inventory history > Journal]]

---

Navigation: Inventory > Item report:
Invent. History
No contents entries on this page 
Contents
The inventory history can be accessed from almost any location where items are shown.
 
Inventory history
Stock overview and planned issues are receipts
Warehouse stock
Current stock in a structure view down to batches/serial numbers/bin locations
Reservation list
Current reservations. Only visible, if the reservation system was enabled. See Reservation list
Posting journal
Transaction history - accessible via button "posting journal". See Posting journal
 
 
Configuration of Inventory history
invhistorie
 
1 Current report on stock and reservations without forecasts or breakdown of customer orders.
Not related to computation displayed in area 5, the current status is displayed.

2 Current stock – for batches and serial number in a structure view
Note: this area is not printed out if you print the view
3 Total of inflow and outflow without consideration of transactions
4 Notes on MRP scenario in area 5
5 MRP scenario: (planning view) Result of last MRP run, which has been defined as standard MRP run.
Important: It shows the moment of the calculation. Following the rules, which have been defined in MRP wizard, customer orders are broken down, forecasts are taken into account and other parameters have effect. The result has nothing to do with the current stock and status displayed in the upper area (1).

View the upper area for current actual stock.

 
 
hmtoggle_plus1	Field description current report of stock and reservations (1)
 
Field
Description
Warehouse stock
Inventory across ALL storage locations except blocked storage locations.
Thereof reserved
Reserved goods of type "warehouse reservation" (beas reservation system)
Blocked stock
Total inventory of blocked batches or in blocked warehouses
If MRP wizard in stored Standard MRP run it was set up, that blocked batches are available, these will not be displayed here. If the option is disabled, blocked batches are displayed as usual blocked stock.
Sales order
Planned issue for customer orders and reserve invoices. Determined by SAP Business One (customer order, field "committed").
Thereof reserved
Reserved quantity for customer orders
Goods issue for Production
hmtoggle_plus1	Planned issue for production
planned quantity as per BOM, less already posted quantity plus canceled quantity. Only work orders are considered which are visible, not completed and not blocked. Planned work orders are not considered.
Note on calculation:
As reference serves the column "BEAS_FTSTL"."TOTALQUANTITY_WHSUNIT" less all already performed issues and receipts. For computation the SQL Procedure beas_invhistory is used.
Blocked work orders BEAS_FTHAUPT.SPERRUNG<>'J'  are considered, if it is a planned order (BEAS_FTHAUPT.PLANNINGORDER=1)
Goods receipt from production
Planned receipt from production less already posted and manually reported quantities plus canceled postings. Only work orders are considered which are visible, not completed and not blocked. Planned work orders are not considered.
Goods receipt from PO
Planned receipt from purchase orders, determined by SAP Business One (Field "ordered". Use the MRP wizard to configure whether unreleased orders should be considered.
Available
Warehouse stock less reservations plus planned receipt.
 
 
Buttons
Button
Meaning
Print
Open printer selection to print the current view
Note: stock report (middle part) is not printed
Posting journal

Open Posting journal
Open document

Open the assigned document, which was marked in the lower list

---

返回 [[主页|Home]]