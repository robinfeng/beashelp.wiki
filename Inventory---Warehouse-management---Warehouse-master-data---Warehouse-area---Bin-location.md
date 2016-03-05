## 库位

---

- [[库位列表|Inventory > Warehouse management > Warehouse master data > Warehouse area > Bin location > Bin location list]]
- [[创建一个库位|Inventory > Warehouse management > Warehouse master data > Warehouse area > Bin location > Creating a bin location]]
- [[颜色规则|Inventory > Warehouse management > Warehouse master data > Warehouse area > Bin location > Color rules]]
- [[扩展虚拟显示|Inventory > Warehouse management > Warehouse master data > Warehouse area > Bin location > Extended visual display]]

---

Navigation: Inventory > Warehouse Management > Warehouse master data > Warehouse Area:
Bin location
No contents entries on this page 
Contents
The bin location is the smallest unit of inventory storage. A bin location can be a palette location, a small storing area or even just a compartment of a shelf in a high-level rack at level x of row y.
beas allows you to store any number of different items, the same items of different batch numbers, or identical items with the same identification (the RFID) uniquely in one inventory location.
 
In a transaction, both the volume and weight of the item are posted in addition to the number of units. A transaction log is also kept for each movement.
beas always posts in the unit of weight "kg" and volume "cm&sup3;". Where necessary, the units stored in the item are converted first.
 
help-hinweisNote: In the current version of the software, there is no check to determine whether an item may be stored in the compartment of an inventory location based on weight, volume, risk class or dimensions. Corresponding rules are yet to be defined.
 
You can define whether stock may be stored or removed for each inventory location, similarly to the storage area.
 
Visualization
The actual dimensions and visualization coordinates can be stored in an inventory location. These do not have to match as an "equalization" or two-dimensional display of a three-dimensional storage area must be possible.
 
Stock removal and storage sorting
A sort order can be saved for removal and storage.
If you select an inventory location using the selection list, the sort order is taken into account.
Automatic inventory location finding is not yet available in this beas version, since there are many different rules yet to be defined.
 
Master data tab
Field
Meaning
Inventory location
A unique identification based on the store
Info
Short text information
Dimension 1-3
Up to 3 dimensions such as: level, row, shelf, etc.
Length
Actual length
Width / depth
Actual depth
Height
Actual height
Deletion at 0 inventory
No function so far.
Block Withdraw
Goods can not be removed
Block Inbound
Goods cannot be stored
Withdraw Significance
Sorting for removal
Stock storage sorting
Sorting for storage
Inventory
Current inventory (can be the total of all units)
Max. weight
Maximum permitted weight (previously only available for information)
followed by: currently stored weight in kg
maximum volume
Maximum permitted volume (previously only available for information)
followed by: currently stored volume in cm&sup3;
Last entry
Date of last entry - this information can be used to create a FIFO or LILO rule
Color
For visualization
Color rule
Determines the rules according to which the color should be displayed. See Color rule
View lower left
Position of the inventory location based on the storage area.
View length height
Visual length and height. The specifications do not have to correspond to the actual size
 
The list is dynamically adjustable, templates are supported.
 
Inventories tab
This window contains the current inventories in this inventory location, including batch/series no., quantity, weight, volume, RFID (if activated) and date / time of last entry.
 
 
see
Color rules
Creating an inventory location
 
---

返回 [[主页|Home]]