## 编辑工具-常规页签

---

- [[维护页签|Inventory > Tool administration > Edit tools > Edit tool - general tab > Maintenance tab]]

---

Navigation: Inventory > Tool Administration > Edit tools:
Edit tool - general tab
No contents entries on this page 
Contents
 
Field
Meaning
Drawing Number
Drawing number of the tool
Item
Tool type
Customer
Tool for customer or from customer
Project
Project for which the tool is used
Use (per shot / lift)
hmtoggle_plus1	Use factor of the tool
If a tool can produce several parts per shot. If the use factor changes, use this field to apply the change to all routing positions.
 
Example: a stamping tool can produce 20 parts per shot. Utility factor = 20.
After certain time, the tool is partly defective and can only produce 18 parts. Using this utility factor, this information can be written directly to all active routings and work orders. Enter 18 to this field and click the tool icon next to it, to apply changes to all routing positions.
Remarks
Any comment on the tool
Store Location
Store location of the tool (option to select the store)
Inventory location
Use only if no item number has been stored. An inventory location can also be stored here without accessing inventory management.
Inventory location of the tool (no parallel connection with inventory location management. This is purely for information)
Number of tools
hmtoggle_plus1	Number of available tools
Note: only information.
If tool planning is needed, entere only 1
Capacity planning
hmtoggle_plus1	Calculating lead time, is the tool taken into account?
By enabling this option, you need to enter times. Planned use of tools is taken into consideration - depending on the calculation type. Tool availability is checked.
Determines the lead time
hmtoggle_plus1	Does the tool determine the lead time?
If enabled, the default times of the tool are transferred to the operation. In this case, the tool influences lead time.
 
Only values are used, which had been entered in "planning". Empty fields are ignored.
 
If more than one tool was stored in an operation and for both "determine lead time" was enabled, only one tool can be activated.
 
Activating or exchanging the tool is possible in Work order structure or in APS - graphic view.
Selectable at time receipt
If active, at time receipt the tool can be selected. The time receipt will be considered at counter reading.
This field is only visible, if "determines lead time" was activated.
Item Number
When tools should be entered or should generate a demand through production, an item entry must be made in parallel to the tool. This entry defines the item entry through which the tool is entered. At the same time, it is necessary to define a tool store in the options into which the tool can be entered for the interim period, if the tool is used. The intermediate inventory should be of the type "Locked inventory".
An automatic transfer of the tool is performed for setup login of an order (only for specific setup report)
 
back to tool tab

---

返回 [[主页|Home]]