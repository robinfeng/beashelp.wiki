## BOM 位置

---

- [[编辑 BOM 位置|Inventory > Bill of materials > Edit BOM > BOM positions > Edit BOM positions]]
- [[替代料|Inventory > Bill of materials > Edit BOM > BOM positions > Alternative material]]

---

Navigation: Inventory > Bill of materials > Edit BOM:
BOM positions
No contents entries on this page 
Contents
BOM List
  Edit BOM
      BOM Positions
          Edit BOM positions
 
The bill of materials specifies the amounts of the components that make up a product. The components in the bill are arranged hierarchically. Enter all subordinated items and raw materials needed for production and assembly of the finished product. Next to material, a bill of material can contain assemblies and phantom assemblies. Also, entries without part numbers are possible - so-called text BOM items. In the Bill of Material can be defined, which belongs to the respective item. Each material is created as an item.
 
 
Window settings and Templates are supported.
Field description See Edit BOM
 
Example: hmtoggle_plus1	Gas Nozzle Sub-assembly
BOM contains:
 
12 Damper Disk Bracket
12 Crimp PC connector 22x 23"
4 Wire 15" green
1 Plate 1"x12,5" Control Mount
 
 
If several operations are needed to manufacture an item, in its BOM to each operation the material can be assigned.
 
Double click on an item opens the editing screen. See: Edit BOM item
 
If a new BOM item is created, which is an assembly, it is broken down when saving
See item breakdown, notes on Item recursion
 
Note: Item version control
hmtoggle_plus1	Item with BOM per item version
This list can be called up via BOM administration. If working with a separate BOM per version for this item, the tabs "BOM" / "Routing" are hidden. These can be selected via item version.
 
 
hmtoggle_plus1	Percentage display
 
It is possible to display quantities of BO positions in % anzuzeigen: Window settings - activate column %
The requirement of single BOM positions is displayed in %. The sum of all quantities equals 100%.
 
Example:
Pos 10 = 3 ml = 60%
Pos 20 = 2 ml = 40%
 
Calculated as follows
 
Single quantity : Sum of all quantities * 100
 
Important:
Units of measure, Quantity factors, "Quantity per"-factor, scrap % and fixed surcharges are not considered. If you use one of these factors, the display will not be correct.
 
Right click menu
Function
Meaning
Open
Edit BOM item (like double click)
Search
Open search menu
New
Create new BOM item
Copy
Create new BOM item by copying one
Delete
Delete BOM item. Multiple selection and deletion is supported.
Report
Open list of stored reports
Next entry
Jump to next entry
Window settings
Open window settings
Renumber BOM
hmtoggle_plus1	BOM is renumbered
The currently visible BOM is renumbered after new sorting. Increments can be set up in Configuration wizard
Duplicate to

Insert from

Protocol
Change log
Formula assigned for active field
A formula can be stored for the selected field


Inventory history
Open inventory history
Difference
Query for difference BOM
Alternative material
Add alternative material
 
 
See
Configuration wizard BOM
Data set selection
Windows
 
 
 
back to item master

---

返回 [[主页|Home]]