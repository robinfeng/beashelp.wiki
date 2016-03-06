## 常规页签

---

Navigation: Production > Resources > Edit resource:
General tab
No contents entries on this page 
Contents
Field
Meaning
Resource
Id of the resource
Group
Name of the group to which this resource belongs
Description
Free text
Type of resource
Select from deposited resource types
Location
Where is the resource located? Locations according to Administration - Warehouse administration - Locations
Branch
Branch, where the resource is located
Service / Register costs
If this option is activated and the resource is selected in a routing position, it is an external operation.
hmtoggle_plus1	An external operation can be reported differently:
-	Time receipt: In addition to time, a pure cost field is available which can be used to input external prod. costs directly
-	Purchase Order: A purchase order can be generated for the routing position. Further fields such as Supplier, Individual Price, Item, etc. are available in the routing position.
Resources of the "External processing" type are not normally subject to capacity planning (deactivate capacity planning), but planning as for normal resources is possible, i.e. a resource such as this can be used, planned and reported like a "normal" resource.
For other handling of external operations or external processing, see External Operations

Employee planner
Defines who is responsible for planning capacities (APS)
Capacity planning
Determines whether the resource should be scheduled. If this option is activated, the "Planning" tab is displayed and further values can be stored in the area of scheduling. If the option is deactivated, there is no schedule planning, the routing position with this resource is not considered in APS.
Pool limit in hrs.
If working with pool management, the maximum number of hours is entered per pool. If there is no hour limit, a 0 is entered.
See Pool
Transit time in days
hmtoggle_plus1	Time, required for transfer from one resource to another
 
Efficiency Rate %
Specifies the % by which the planning time needs to be multiplied.
In this way, planning time can be influenced by the resource.
Ratio between planned time and actual time: entering an efficiency rate you can manipulate the planned time via the resource.
hmtoggle_plus1	Example
Single operation per op.sequence
If enabled, to the operation sequence, to which the resource has been assigned to, only one employee may logon. That means several orders may be registered to that resource, but per operation sequence only one employee may be working.
Work order grouping
Determines, whether several operations may be processed at once on that resource
several orders can be processed at once on on that resource
 
hmtoggle_plus1	Enabled
Multiple orders can be processed in parallel on this resource. The option is activated by default. This is only considered in the new FDC – Open Work Order or in Pool list with multiple selection.
 
hmtoggle_plus1	Disabled
If an order was already registered on a machine (Resource), a second one can not be registered. In the logon screen on resource selection page a sign "no entry" is displayed.
 
hmtoggle_plus1	Upgrade Information:
If work order grouping is to be disabled in general, enter the following statement
update "BEAS_APLATZ" set "MEHRMASCHINENBEDIENUGN"=0
 
Same start and end date
Only visible, if work order grouping has been activated.
If several work orders are registered in the resource by one person, at logoff for all work orders the same start and end date is set, all are displayed in a list.
Standard parallel time calculation is disabled. The complete lead time is distributed to the time receipts.
See Order logoff Start/End date
Active
hmtoggle_plus1	Set up, if resource is selectable or not
If active, (default) the resource can be selected. 
If disabled, the resource is no more available for selection.
Note:
In this case, you can still use the resource. In existing master data and work orders the resource needs to be replaced manually, if to use another one.
APS-Optimization continues to use this resource, as long as it is stored in resource groups. This switch is no blocking flag.
(beas9.0-0004-021-000)
 
back to edit resource

---

返回 [[主页|Home]]