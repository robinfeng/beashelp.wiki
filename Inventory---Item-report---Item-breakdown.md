## 物料展开

---

Navigation: Inventory > Item report:
Item breakdown
No contents entries on this page 
Contents
Description indicator Item - Resolution
 
About the indicator "mode of procurement" and "resolution" can be determined, as the item in the MRP, recalculation, work order and post calculation is treated The MRP indicator affects only on the resolution itself The MRP calculated order-related item as well as the warehouse-related assemblies.
 
The following types are available:
 
Buy
No breakdown
Possibly stored bills of materials and routings are not considered
Provision parts
The bill of materials contains provision parts included in goods receipt.
see provision parts
 
Produce
Storage related
This is an assembly that is manufactured for storage. Sub-assemblies are produced separately.
 
Assemblies can be produced order related, when in BOM item - breakdown the respective option was selected.
In order recommendation report these assemblies will be still treated as stock related assemblies.
 
Note on lot sizes
If a lot size was stored and it is a sub-assembly, it will be considered in pre-calculation
See Pre-calculation - Display and lot sizes
 
 
See BOM position - breakdown
Order related
This is an assembly that is produced by order, i.e. the sub-assemblies are produced together with the main assembly.
 
Note on Order recommendation report:
In order recommendation report a store related balance calculation for order related item is only possible in case the reservation was activated.
 
If the reservation was not activated, no balance can be calculated because stock items are not linked to sales orders, and beas calculates always order related.
 
Note on Changes:
If the scheduling ID of an item is switched from "storage related" to "order related", the order recommendation report would display incorrect results, due to missing links to peggings.
 
The link between pegging (customer order) and replenishment (work order) is established by reservations. Different types can be defined in Configuration wizard - Production - Reservation
 
Note on lot size
For order related sub-assemblies lot sizes are not taken into account. Exception:If in Configuration wizard - Production - Create new Sub-assemblies: consider lot size was disabled. This affects pre-calculation
See Display and lot size
 
Note Recursion
If assembly and BOM item are the same, there will be no further breakdown of the BOM item. See Edit BOM
Phantom Assembly Group
This is a phantom assembly, i.e. its routing and bill of material are part of the assembly used.
If the item has the type "Pseudo item", then it behaves as an item with scheduling "Phantom assembly".
 
Set Item
The bill of material is not broken down in production but already in the order.
Template
Same as SET item
No breakdown
Bill of material and routing are not considered
 
see: Configuration wizard - Production - Reservation
BOM position - breakdown
 
back to item master

---

返回 [[主页|Home]]