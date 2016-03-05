## 仓库区域

---

- [[库位|Inventory > Warehouse management > Warehouse master data > Warehouse area > Bin location]]

---

Navigation: Inventory > Warehouse Management > Warehouse master data:
Warehouse Area
No contents entries on this page 
Contents
A rack, a single storage position, or a high-level rack can form a storage area. A storage area can have up to 3 dimensions (e.g. level, row, shelf) and consist of any number of bin locations. Any number of storage areas can be created per store.
 
For visualization, you can specify the coordinates and color for each storage area. There are two views:
1. Store View: Displays the entire store, together with the storage areas in the corresponding color at the corresponding coordinates - viewed from above (i.e., length x width)
2. Area view: Displays a storage area from the front, i.e. length x height
 
Storage area
Storage Area
ID for the storage area (must be unique throughout a store)
Info
Short description of the storage area
Block Withdraw
If activated, nothing else can be taken from this storage area.
Block Inbound
If activated, nothing else can be posted to this storage area.
Create Automatically
No function so far.
Type
Storage areas can be allocated to types.
Dimensions
Specifies the number of dimensions.
Dimension 1 = level
Dimension 2 = row
Dimension 3 = shelf
These can be named as wished, but the names must follow the sequence above.
If only a row is defined, and no levels, "1" must be entered for dimension, and "row" must be entered for dimension 1.
Max. volume in dm³
Defines the maximum permitted storage volume.
In addition to the inventory, beas also enters and issues the volume in the storage locations. It will be converted always to dm³.
However, there is no entry block when the maximum volume is exceeded in the current version.
Max. weight in kg
hmtoggle_plus1	Enter the maximum permitted total weight
The current weight utilization is displayed in addition to this in %.
 
At postings the current weight is determined from Item master - Purchase - Netto weight. The weight is converted to kg at the moment of posting.
 
Note: If the weight is changed in item master subsequently, the display will be incorrect.
Visualization
Type of visualization. So far, only "dimension 1 x dimension 2".
Position from lower left
Specifies the position of the storage area in the store from the bottom left in meters.
Width, length, height
Specifies the dimensions of the storage area.
help-hinweisNote:This is visualization information only; it does NOT have to match the actual sizes.
Color of area
Defines the color for visualizing the storage area.
Color of inventory location
Defines the color of the location. However, the color can also be specified separately on creation.
UDF 1...4
Up to 4 UDF can be created if activated in Configuration wizard
 
Bin locations tab
Displays the inventory locations created.
Inventory locations can be created and managed individually or they can be created as a batch.
For more information see Inventory location
 
Extended tab
Use this tab to input a script for extended visualization of the storage area (storage area view).
The object for visualization is called "vi"
For more information see "Working with the visualization object"
 
 
back to bin location master data
 
---

返回 [[主页|Home]]