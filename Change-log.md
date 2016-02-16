## 变更日志
---
In change log all changes of master data and movement data are logged. This screen can be called up from various windows via right click - change log.
 
All changes of master data and movement data are saved to one table, separated by types. Changes are saved on field level, that means, for every changed column a new entry will be generated.
Changes, logged in SAP Business One are not logged in beas - change log. For example Item master data
 
There is no automatic deletion of the entries, but you can use the Archive data function for manual remove.
 
 
Field
Description
Typ
Main area eg. "Work order" for manufacturing
Typ 2
sub-category
Id 1
ID (Item ID, Document number etc)
Id 2
Sub-ID (BOM position, Manufacturing position etc)
Id 3
Additional sub-ID (Production BOM position, Production Routing position)
Typ
Type of change
Change
Field change
Delete
Deletion
New
New entry
Info
Information
Column
Name of changed column
Old value
Old, previous value
New value
New value
Change
Date and time of change
By
User ID, who executed the change
Reason
Change reason
In configuration wizard you can activate a basic entry for changes in different areas. This is shown here.
Key 1
Data base - field name of changed column
Key 2...8
Various meanings, depending on thy data type.
Example: Order time receipt
 
 
Window: system_aenderung_browse