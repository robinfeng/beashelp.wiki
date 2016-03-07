## 替代资源

---

Navigation: Production > Capacity Planning > APS > Graphic View:
Alternative Resources
No contents entries on this page 
Contents
For detailed machine planning, it is necessary to determine in an easy way the resource to which a work sequence should be dispatched.
 
There are different concepts for this:
Multiple machine resources
The easiest and most effective way is to create a resource that maps multiple machines or persons. To do this, you must enter the number of machines in the "Machines/Persons" column in the resource, e.g. 4 if there are 4 machines in this group.
Advantage: The APS automatically distributes resources between the 4 machines.
Disadvantage: Detailed planning is not possible in this way (to which machine exactly). However, it should be examined whether this option would be beneficial.
Alternative Operations
The most accurate way is to store alternative operations.
Advantage: You can specify exactly which machine is to be used and what its throughput time is.
Disadvantage: This entails a great deal of effort and only makes sense in very specific circumstances.
For more, see Alternative resources.
Resource Groups
In Master Data / Resources, a resource group is created and the individual machines are then stored. In the resource group, you must insert a resource type "Group" and store this in turn in the routing sequences, i.e. dispatching is performed to a group, not to a machine/person.
You only actually specify which machine processes this work sequence during planning.
Advantage: Accurate planning is possible at machine/person level.
Disadvantage: This accurate planning takes up time on the user side and is not always advantageous.
 
This chapter describes the use of resource groups.
 
1.	Creating a resource group under Master Data / Resources
ressourcegroup1
 
2.	Assign existing resources to this group or create new resources under this group
ressourcegroup2
 
3.	Create a resource and activate the Resource Group field
ressourcegroup3
 
4.	Insert the resource group in the routing
ressourcegroup4
 
 
You can now create production orders.
In the graphical view, all resources of this group are now displayed when you click on the work sequence in question.
You can switch back and forth between these resources with a simple mouse-click. The change in utilization is displayed immediately.
ressourcegroup5
 
---

返回 [[主页|Home]]