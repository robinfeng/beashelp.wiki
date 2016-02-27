### 采购收货

---

Name
Description
PO Goods receipt post to warehouse
Define the purchase warehouse to which goods are posted, if "only QC-warehouse" is set at "create QC-order at posting".
Only warehouses of goods receipt type may be chosen.
Administration - Setup - Inventory - Warehouses- Button Extended - create new warehouse, select goods receipt type and save.
This settings affects beas PO goods receipt.
Note:
In warehouse management a goods receipt warehouse can be defined also. That one has a higher priority.
See
Edit warehouse master data
Goods receipt - Field description
Only book to QC-warehouse if
Define the behavior of  beas PO goods receipt:
Only if QC plan exists:
A posting on a QC-warehouse will be made only if the affected item has deposited a QC plan, otherwise a goods receipt is posted to the warehouse, which is stored in the order.
Always:
independent of whether a QC-plan exists or not: goods are always posted to the incoming goods warehouse, which was defined at "Incoming goods at warehouse"

---

返回 [[主页|Home]]