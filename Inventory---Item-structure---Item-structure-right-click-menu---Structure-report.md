## 结构报表

---

Navigation: Inventory > Item structure > Item structure right click menu:
Structure report
No contents entries on this page 
Contents
Via item list and item structure you can call up the structure report. (beas 9.1 PL: 08)
The report "item structure" accesses the same function.
 
The structure report displays the total structure for one item, for one I-Version, for one period of validity or for a variant.
 
Query parameters
Function
Description
Item
Item to display
I-Version
Which I-Version of the item is to be displayed. If empty, the version stored in item will be used
Variant
Which variant to display (A-Z). See Variants
Date
In BOM and routing you can store the validity period. Here you define, for which period the report is created.
Lot size
For which amount to create the report (usually the lot size)
Routing
How to display the routing
nein
no display
normal
as in item structure
per BOM
routing positions are displayed directly under the assigned BOM positions
Max. levels
Display down to which structural level
 
hmtoggle_plus1	Notes:
Tools, alternative or parallele operations are not considered, the same applies for all connected rules.
Scrap factors are not considered.
Phantom assemblies are displayed like normal ones.
Authorizations for item and material groups are considered. If a user has no right to view a certain BOM, it will not be displayed.
 
hmtoggle_plus1	Technical information
In table "BEAS_REPORTAUSWERTUNG" a report will be generated, the Variable "id" is returned.
Use select * from "BEAS_REPORTAUSWERTUNG" where "ID"=<id> order by "NR" to put put the report.
 
ID
Art=50 = BOM position
Art=52 = Routing position
 
If this window is called up from a report (eg Reports - Item structure), clicking on "display" the window is closed and a Crystal report is opened.
 
Report view
Click the Button "View" to view the report. Window settings and Templates are supported.
It is a table form. Structures to expand are indicated by a Plus-characters.
 
Important fields
Function
Description BOM position
Description Routing position
+
Toggle the structure depth

Level (Structure)
Toggle the structure depth, next to it the item number is displayed

...
Icon stored in BOM and routing

Level
Structure level

Position
Alphanumeric position from BOM or Routing

Pos Id
Internal position ID

Item
Item number
resource ID
Designation
Drawing number from I-Version or from item
Activity
I-Version
I-Version ID according to BOM position

Drawing number
Drawing number of item or I-Version
Operation number
Single
"Quantity per" in item consumption units
Job time in minutes per "Quantity per" consumption unit
Total
Total quantity per lot size
Note: production lot sized in sub-assemblies are not taken into account. There may be different results than in pre-calculation.
Note: scrap factors are not considered.
Total required time per lot size
%
Percentage of BOM position of total quantity. Works only, if all positions have the same UoM.

BOM
Used BOM

Assembly
Entry belongs to which assembly

Type
50 = it is a BOM position
52 = routing position

---

返回 [[主页|Home]]