### 宏

---

In this screen the Macro is defined. Select one and click Edit.
Additional information on Macro structure
 
Field
Meaning
Number
hmtoggle_plus1	Number of Macro
Creating new, a number can be entered manually. You can define number ranges.
 
Allowed range
100.000 - 99.999.999
 
If no number is entered, the next free number will be used.
Screen
Window title (psr-file) in which the Macro will be executed. Filled automatically.
Name
hmtoggle_plus1	Macro name
A unique name is to be entered (mandatory field)
 
The entered text is not translated into user´s language.
Left to the entry field there is a script-icon. Click it to open a script editor. There you can define using script, which report to be used. Use the variable "value".
 
Example:
setvar=value=Report Name from Script
 
If a script is stored, the icon is displayed in red.
The script is executed at call up of a pre-view / print function or via menu entries "Master data report", "Production report"
 
Simple entry
Disabled: in case of Crystal-Reports. This can be selected directly. Enter only variables (see Variables)
Enabled: different types of output can be defined. see:macro structure, Output formats
Type
System macro: updated automatically with each beas updated. Please do not change.
Standard macro: Standard report which is imported at initial installation or selecting Report administration -  Reset standard. Changes are allowed.
Customer macro: customized macro which can be changed. Default setting.
Sorting
Determines the order of display
macro selectable with
Determines, at which action ( with which application) the macro may be selected: view, print, Fax, E-mail, PDF, Excel, Word
Authorization
Select authorization
Business partner
Select business partner. Report available only if the business partner is active. This works only for SAP Business One sales and purchase documents.
Stations
Select stations where the macro is available
User
Select authorized users for this macro
Script
hmtoggle_plus1	Store a script to control the visibility of the document
 
Module
Enter the name of a registered module
Start before extension: API
Functions to be executed in advance: eg. process data in temporary tables. Which API´s are available depend on the current screen. See API
Set print sign
Print: only for direct printing the printing ID is set, not for preview
Always:also for preview is the printing ID set in work order
Print planned order
No: work order of the "planned" type cannot be printed, even if marked (default setting)
Yes: planned work orders can be printed, too
 
 
Tabs
Name
Description
Definition
Defines the macro and the pre-generating function (this screen)
Variables
Defines variables to be set up or queried in advance
macro step
Defines the sequence of a macro.
Scripts
Scripts can be stored, which are executed before or after the macro is called. Loop statements are also possible.

---

返回 [[主页|Home]]