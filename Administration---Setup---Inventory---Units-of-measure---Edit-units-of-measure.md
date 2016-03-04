## 编辑计量单位

---

Additional details for units of measure can be defined here. The window cam be called up from SAP B1 unit of measure - right click - Extended or via beas units of measure list - extended
This is an extension of SAP B1, no deletion is possible. To delete, use SAP Business One - units of measure.
 
More notes on units of measure See Units of measure
 
Function
Description
Extended
Call up window SAP Business One - Units of measure
 
Field definition
Field
Description
Unit code
Short designation of unit. Identifier field: some special characters are not allowed identifier fields: see message numbers - special characters, space
Description Singular
Unit singular (can be used for report printouts)
Description Plural
Unit plural (can be used for report printouts)
No. decimal places
hmtoggle_plus1	Here you specify how many decimal places should be displayed for this unit of quantity.
It is a pure display setting. beas essentially works with 6 decimal places and posts with the number of decimal places configured in SAP - Administration - System - General Settings - Display under Decimal Places.
 
Example:
kg = 2 decimal places
Inventory = 1.523 kg, in beas area an inventory of 1.52 kg is displayed
Inventory = 1.56 kg, in beas area an inventory of 1.52 kg is displayed
 
help-achtungIn beas, numbers are always formatted according to the Windows settings (Control Panel – Regional Settings), since all beas fields are input fields conforming to Windows
 
Planning rounding
Relates exclusively to forecast quantities in the MRP run.
Planning decimal places
 
hmtoggle_plus1	Determines rounding for forecast in MRP
Note:
Rounding methods presented here, refer to forecast computation in MRP.
 
Possible settings:
 
Commercial: round up from 5, round down below 5
round up: always round up
round down: always round down
 
Scheduling Example:
Scheduling: 50 pieces for the current month
It is the 20th of the month
Results in a requirement of 50 : 30 days/month * 20 = 33.3333
 
When planning decimal places, the number of decimal places is specified and the type of rounding is specified during rounding.
 
 
Rounding Examples:
Requirement 33.33  1 Decimal place
Commercial: 33,3
round up:       33,4
round down:        33,3
 
Requirement    33.45 0 decimal places
Commercial     34.0
Round up        34.0
Round down    33.0
 
BOM default rounding
hmtoggle_plus1	Defines default for rounding
BOM items can be stored in any unit of measure. A rounding definition can be stored in BOMs. Here you can specify the rounding default to be used for this unit of quantity when creating a new BOM position.
 
Rounding affects the total result - computed per warehouse unit, not per piece or consumption unit.
 
Example
Requirement 0,03 per piece
Rounding: multiple = 1
Production: 30 pieces = 0,03 = 30 = 0,9
Requirement = multiple of 1 = 1 pcs
 
Available rounding methods:
 
commercial
round up
round down
multiple of
no rounding
 
Requirement 33,33  1 decimal
commercial : 33,3
round up:       33,4
round down:   33,3
 
Requirement    33,45 0 decimals
commercial     34,0
round up         34,0
round down     33,0
 
Compute multiples
 
Multiple = 1
0,5 = 1
0,7 = 1
1,1 = 2
 
Multiple = 2
0,5 = 2
0,7 = 2
1,1 = 2
2,0 = 2
2,1 = 4
 
BOM default decimal places / multiple of
Number of decimal places to which the number should be rounded. If "multiple of" is selected, the factor is specified here.
 
 
(window basis_me_edit)

---

返回 [[主页|Home]]