## 前期计算功能

---

Navigation: Sales > Precalculation > Precalculation Controls:
Precalculation Functions
No contents entries on this page 
Contents
There you can change the calculation scheme, pricing, etc. First select, then update (click replacement icon clip0001)
An update can also be made when new prices are imported, or the calculation schema is to be updated.
 
Field
Meaning
Schema
Change or update calculation schema
Material valuation
Change or update valuation. Use the "replacement" icon clip0001
to read in prices new. All further settings as Material valuation 2 are considered.
 
See Pre-calculation - Material - Purchase price
Material valuation 2
Second valuation method, in case the first one does not return a price. If there also no price can be determined, the row is marked red and a warning message is issued. See Configuration wizard - Pre-calculation beas9.0-000-003-010
Variant
hmtoggle_plus1	Change variant
Scrap (Item)
There you can change the scrap for all items.
Calculate automatically
If this option is disabled, no automatic calculation will be performed, if something is changed in the calculation. In this case, the re-calculation can be started manually. (Tab Edit - button Calculate)
Always determine current material price
 
If active, the material price and the price for external service are always determined using the current price list. Settings is taken from calculations schema. See Calculation schema
For external operations this option is considered from beas9.0-000-004-053
 
Upper Buttons
Button
Function
Import
hmtoggle_plus1	Import BOM from text file
 
Click to select a text file in following format: Item (Tab) Quantity (linefeed) Item (Tab) Quantity
(Tab) = Ascii-character "9" (linefeed) = Ascii-character 13 and 10
 
Note: BOM items are inserted to the current position. If the cursor is on an assembly, the BOM is inserted to that assembly. If the cursor is on a BOM item, imported items are inserted before that position.
 
After import, the complete calculation BOM is renumbered and prices are read in again according to the set up pricing.
 
If an assembly is stored in the import file, the assembly is broken down during import. If an item was not created before it is imported nevertheless.
 
---

返回 [[主页|Home]]