## 库存

---

Navigation: MRP > MRP Wizard > Detail:
Inventory
No contents entries on this page 
Contents
Material requirement planning
  MRP wizard
      Planning scenarios
          Detail
              Pegging and replenishment
              Breakdown replenishment
              Inventory
              Forecast
              Resources
              Computation
              View
              Authorizations
 
 
Inventory
Field
Meaning
Balance: consider reservations ?
Deactivate:reservations are completely ignored.
Activate: first, reservations are subtracted from stock. From outflow internally  reservations are subtracted, leading to a "neutralization" of reservations in balance calculation. In the end, the balance does not change, the switch determines only the moment, at which a reservation is subtracted.
See Order recommendation view - requirement - balance
Consider warehouse location filter at transactions
hmtoggle_plus1	Consider warehouse area filters at transactions
 
In MRP wizard - Planning scenarios - warehouses you can define warehouses to be considered at calculation
 
This is to define consideration for planned inflow and outflow.
 
Example: If in calculation process, you want to see only the documents on transactions but not the current stock, please uncheck the warehouse in "Warehouse".
 
Enabled:
Warehouse area filter is considered. Planned inflow and outflow is greyed out, balance is not affected.
 
Example: take into account only parameters from master data like minimum inventory, but no planned transactions.
 
Disabled:
Warehouse area filter is not considered. Planned inflow and outflow is displayed always, independent of the stored warehouse.
 
The balance is affected according to the transaction made (Sales order, purchase order, work order)
 
Affected:
All kinds of sales documents (sales order, advance invoice etc.)
Production inflow
Production outflow
Purchase documents (PO, quotations etc.)
 
Documents, which do not have stored a warehouse (eg. blanket agreements) forecasts and SCM-entries are always displayed.
 
Disabling the filter, the option "Dependent requirement of issues without valuation" is displayed.
Dependent requirement of issues without valuation
hmtoggle_plus1	Include planned issues without valuation into calculation?
If active, the dependent requirement of non valued, planned transactions will be calculated.
 
No affected: work orders, because their BOM requirement was already planned
 
Example: Sales order for a bicycle on warehouse, consists of two wheels from warehouse 01
MRP run for warehouse  01
Warehouse filter for transactions is on.
 
If the option above is enabled, the requirement of 2 wheels is calculated and valued because the goods are stored in warehouse 01.
 
Blocked batches are available
If this option is activated, blocked batches are valued as an available stock at inventory calculation. This option is activated by default.
 
 
 
---

返回 [[主页|Home]]

