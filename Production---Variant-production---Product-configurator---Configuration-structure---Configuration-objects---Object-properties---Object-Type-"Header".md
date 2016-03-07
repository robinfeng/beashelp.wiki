## 页眉"对象类型

---

Navigation: Production > Variant production > Product configurator > Configuration structure > Configuration objects > Object properties:
Object-Type Header
No contents entries on this page 
Contents
Basis definitions, as usage of prices, item designation and data transfer to SAP Business One sales order / quotation can be set up by clicking the header icon  () in the 1. row of the product configurators with double click.

 
The following fields and properties are available:
Field
Description
Name
Item name (item number) After calling the configurator, this name is displayed at the top in the navigation area on the left
 
 
Price tab
Feld
Description
Use prices
In configurator prices are used and displayed in the configuration structure. (correct definitions assumed)
Use BP prices
Prices are used from the price list of the business partner currently entered in sales order / quotation
(Selection only possible for "use prices")
Use total BP discount
The defined total discount from business partner master data is considered.
(Selection only possible for "use prices" - NOT for "use BP price list")
Default settings price list
Select from a default price list. This price list can be changed at any time in blue "definition" group in the navigation area of the configurator.
(Selection only possible for "use prices" - NOT for "use BP price list"
Local currency
Local currency is displayed in the configurator (eg. "EUR") as defined in SAP Business One.
(Selection only possible for "use prices")
System currency
System currency is displayed in the configurator (eg. "EUR") as defined in SAP Business One.
(Selection only possible for "use prices")
Transfer prices to SAP Business One
After finishing the configuration the determined price of the current variant is transferred to the SAP Business One form.
(An additional script in project folder is needed)
Script-for data transfer
(Selection only possible for "use prices")
 
 
 
Text Description / Short designation tabs
Field
Meaning
Transfer to SAP Business One
Transfer short designation from detail area in "definition" part of the configurator to the SAP Business One form. (An additional script in project folder is needed)
Script-for data transfer
Generation active
Short designation shall be created from existing parameters, Set-Objects etc. as defined in field below
Insert parameter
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
 
 
 