## "设置"对象类型

---

Navigation: Production > Variant production > Product configurator > Configuration structure > Configuration objects > Object properties:
Object-Type "Set-Object"
No contents entries on this page 
Contents
A Set-Object (mmontage) is a variable, to which any values or formulas can be assigned

The flowing fields and properties are available:
 
 
Field
Description
Parameter
Object name
Insert Parameter
Display all already defined parameters and set-objects. Makes easier to generate the description text for field below.
Script
Setup used syntax to define text of short designation
(MS-SQL, JavaScript-Form, Java-Script, VBScript Formel, VBScript)
"Check"-Button
Check for syntax errors in the entered string to generate the description
Entry field
To this field the links to parameters are entered. All configurations and set-objects can be used.
Example (SQL-Syntax): case '[form]' when 'u' then 'ultra ' else 'normal' end
                          or: This is a '+'[parameter1]'+' in color '+'[parameter2]'