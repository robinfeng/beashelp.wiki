## 字段级别的公式, 表格, 变量和 beas 脚本

---

- [[分派公式至激活的字段|Production > Variant production > Variant generator > Customizing bills of materials and routings > With formulas, tables, variables and be.as script (on field level) > Assign formula to active field]]
- [[公式列表|Production > Variant production > Variant generator > Customizing bills of materials and routings > With formulas, tables, variables and be.as script (on field level) > List of formulas]]

---

Navigation: Production > Variant production > Variant generator > Customizing bills of materials and routings:
with Formulas, Tables, Variables and beas-Script on field level
No contents entries on this page 
Contents
 
Bills of materials:
 
If you double-click on a BOM position in the Bill of Materials area in the item master data sheet, a processing window for that BOM position opens. A formula or product configurator variable (variant) etc. can be stored for all properties of the BOM position (except field "Position") identified by the symbol to the left of the input fields.
 
help-hinweisNote:  
The  symbol can be displayed by right-clicking in a free
area of the processing window
(Display Formula fields).
 
 
 
Clicking on the symbol in front of the input field will open a window containing the type and name (value) of the allocation.
 
 
The following types (source types) are available:
 
Type
Meaning
Formula
Reference to a formula from the Variant Generator area
Table
Reference to a table from the Variant Generator area
Variant
Reference to a parameter or “set” object from the variant. Example: If there is a “set” object in the configuration structure that calculates the quantity of screws required for a sofa, the value of the parameter can be accessed here.
Item field
Reference to an item property, i.e. information stored in the item master, e.g. length, width, drawing no., etc.  (for current item)
Work Order
Reference to information stored in the customer order
Order line
Reference to information stored in the order line
Manual
Manual input is required for this field (e.g. quantity) during calculation of the bill of materials
beas-script
Reference to a script stored in the variant generator (e.g. for calculating the order position, material quantity, etc.)
 
 
 
The list described above appears when you press the right button of the "Type" field.
 
 
For each BOM position, you can input, for example, the quantity depending on the specifications entered in the variant using the references described in the above table. For example, if the quantity of the cover fabric is calculated in the product configurator depending on the size of the sofa - e.g. using a “set” object material_quantity, that contains the corresponding value, a reference to this “set” object can be defined for the quantity field of the BOM position. This value is then copied to the BOM position field when calculating the bill of materials.
 
The same procedure is possible for the item field of a BOM position - items on a bill of materials can be exchanged in this way. For example, if there is a parameter cover fabric, in the configuration structure that can accept the values MatRed and MatBlue from a reference for the item field of the BOM position (where MaterialRed and MaterialBlue Matorange is replaced by MatBlue must be existing item numbers).
 
 
help-hinweisNote:        
The procedure for working with references can be used for all properties
of a BOM position or operation that have the symbol.
 
 
 
 
Routings:
 
As in the customization of BOM positions, routing positions can also be customized by storing references to the variant.
 
 
Customizing the routing description
 
In addition, in the operation description, additional information on the BOM, or item, information from a formula or variant can also be stored in the description of a routing.
Placeholders can be inserted into routing descriptions for this purpose. These placeholders begin with < and end with >. All variables as well as separate formulas, tables, types of origin, etc. can be inserted.
 
The origin itself is defined in the placeholder using type of origin. and :.
The type "Script" is used if the type of origin is not specified.
 
TYPE
Description
f:
Source is a formula, e.g. <f:MyFormula>
t:
Source is a table, e.g.. <t:tab4711>
i:
From assembly – item master:
e.g. <i:itemname> =  Item name
v:
Variable which can be defined as necessary:
e.g. <v:var0815>
c:
beas-script. Can be defined as a type of origin definition,
e.g.:
<c:e_belnr_id> Document number from work order,
<c:e_aplatz_id> = resource ID of the routing position
p:
Parameter from a variant. <p:so_sofa_length>
 
 
 
Example of an operation designation:
 
<c:e_quantity> * Cutting to size according to drawing number <i:u_dnr>
Color: <v:u_color>, length: <v:length>, width: <v:width>
 
with:
 
e_quantity:        e.g. from beas Script the value "5" gives
u_dnr:                Drawing number, e.g. "ZN 078 12345"
u_color:                e.g. red
length:                e.g. 20
width:                e.g. 10
 
the following information results in the Designation field:
 
5 * Cutting to size according to drawing number ZN 078 12345
Color: red, length: 20, width: 10
 
 