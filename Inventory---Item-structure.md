## 物料结构
---

- [[物料结构右键菜单|Inventory > Item structure > Item structure right click menu]]

---

Navigation: Inventory:
Item structure view
No contents entries on this page 
Contents
In addition to the item, the item structure view also shows its bill of materials, routing, tool list, etc., thus representing many details. This list can also be searched and filtered.
 
The list can be sorted, filtered and printed.
There are some restrictions in structure lists:
- Column width is adjustable using the vertical line in header at short description and quantity
- Export possible only to limited extent
 
 
itemstructur_baugruppe Item
   item_bom Material, BOM item
   itemstructur_baugruppe Sub-assembly
   operation Operation Item
       ferttool Tool, alternative or parallel resources
 
 
The item entries are shown through symbols. Double click on an entry to open Item Master Data
For more information on the meaning of the symbols, see Work order
Additional bitmaps are shown in the item structure:
 
Icon
Meaning
 itemstructur_baugruppe
inventory-based in-house production (turquoise font in MRP)
 itemstructur_auftragsbezogen
order-related in-house production (blue font in MRP)
 item_bom
Bill of Materials Item
operation
Operation (various icons depending on type)
BOM deactivated
BOM position deactivated
tool-gesperrt
Item master record (assembly, purchased item) locked
BOM variant
Variant flag: Small "F": Formula, table, or script stored (in bill of materials, routing or item)
 
Phantom item
 item_bomA
(green A) BOM position is backflushed
item_bom10
(Red number) BOM position belongs to specified position
operation_parallel
Parallel operation
ferttool
Tool
fertalternativ
Alternative resource
itemstructur_setitem
SET item (SAP Business One BOM type set item)
 
 
hmtoggle_plus1	Right click menu
Right click menu
Edit, delete or insert item, BOM or operation sequence. Available functions depending on the entry type  (BOM ,routing).
5 tabs are available in right click menu
1. tab:
Function
Description
Edit item xxx
Open item master for the selected item
Delete Copy item xxx
Delete selected item
Copy item xxx
Selected entry is copied and created as new item with a new ID to be entered. New creation screen opens
New BOM position
Insert new BOM position
New operation
Insert new operation
Cross reference
Open Item cross reference
Invent. history
Open Inventory history
Expand all
Expand the selected entry completely
Structure search
Search is performed not only at item level, but also in sub-BOMs. If the string is found, the structure is expanded and the cursors lands on the item. You can search for: item number,  drawing number, match code etc.
Calculation
Create a pre-calculation for the selected item/assembly
 
 
2. tab
Function
Description
Load BOM+routing
Add BOM and routing from another item
Load BOM
Add BOM from another item
Copy BOM to item...
Copy BOM to another item
See Copy BOM
Load routing
Add routing from another item
Save routing in item ..
Copy current routing to another item
Change log
Change log for the current item. Changes in BOM and routing are logged. Changes in item master are to be called up via SAP Business One.
Renumber routing
Routings are renumbered.
Renumber BOM
BOMs are renumbered
Renumber all
Routing and BOM are renumbered
Difference BOM
Compare differences between two BOMs
 
3. tab
Function
Description
Item batch change
Mass change function for items. see Item batch change
BOM Item batch change
Mass change function for BOMs. see Batch change
Routing batch change
Mass change function for routings. see Routing batch change
Calculate resources
Necessary material and resources are calculated, saved accumulated, if the option is enabled. For assemblies the lead time can be calculated based on lead time
 
 
back to Item structure
 
 
 
Button
Description
Search
Open selection screen for search criteria
Edit
Edit entry
New
Create new item
Note: a default item is copied See Create new items
Delete
Delete item
Reference
Open Cross reference
Search field
Search for the following terms
Item number, Item designation,  Drawing number and External designation
 
 
see
Window
Item Master
 
---

返回 [[上层|Inventory]]