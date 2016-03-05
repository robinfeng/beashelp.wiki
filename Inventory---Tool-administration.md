## 工具管理
---

- [[编辑工具|Inventory > Tool administration > Edit tools]]

---

Navigation: Inventory:
Tool Management
No contents entries on this page 
Contents
beas is equipped with complete tool administration, which is supported in pre-calculation and in manufacturing.
Tools can be maintained, variation costs recorded and drawings and documents stored.
Tools can be entered and requirements can be administered via the routing.
 
Note: in post-calculation tools are currently not supported.
 
beas supports the following types of tools
 
Field
Meaning
Utility
The simplest type are utilities. These have no imputed costs, do not influence capacity planning, and have no maintenance process.
Utilities can be used for example in quality control orders
see QC-inspection plan
Tool without resource planning
Tools with purchase and maintenance costs but which have no effect on resource planning.
Tools with resource planning
Tools with purchase and maintenance costs, which only exist once, are uniquely defined in tool management, and so are also reserved.
Tools that influence the throughput time
Tools with purchase and maintenance costs, which only exist once, are uniquely defined in tool management, and influence the throughput time of the main work sequence. Any number of tools of this type can be stored per work sequence, but only one such tool can be active at a time. The throughput time (defined in Operation - Tools tab) is transferred to the work sequence once the tool entry is activated.
 
Tool costs in pre-calculation
Tool costs can only be considered in pre-calculation by creating a costing object. Although tools are stored behind routing positions, the costs are not summed there. Tool costs may be issued separately only in the sum objects.
 
1. Create two types of costs
2. Store these types of costs in the tool
3. Insert two surcharge objects in calculation, referring to the respective cost type. Then, the tool costs can be included in the sum.
 
linktraining
Tool costs in pre-calculation
 
 
Tool Management tab
Tab
Meaning
Tools
Definition of tools
Utility
Definition of utilities
 
Important: Data on tools and utilities is stored in the same table. For this reason, utilities and tools must not be given the same ID.
 
 
linktraining
Training module 07 Tools
 
 
 
---
返回 [[上层|Inventory]]