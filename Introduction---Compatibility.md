## 兼容性
---

- [[文档结构|Documentation structure]]
- [[集成 SAP B1|Integration into SAP B1]]
- [[版权|Copyrights]]
- [[产品生命周期|Product life cycle management]]
- [[路线图|Roadmap]]
- [[兼容性|Compatibility]]
- [[beas 用户界面|beas user interface]]

---
Compatibility beas with SAP Business One
 
System
SAP Business One - Version
compatible from
compatible until
End of support (for SAP B1)
MSSQL
SAP 8.8
beas 8.8-xxx-xxx-xxx  
beas 9.0-000-000-xxx
2013
MSSQL
SAP 8.81
beas 8.8-xxx-xxx-xxx
beas 9.0-000-000-xxx
Mid 2013
MSSQL
SAP 8.82
beas 8.8-xxx-xxx-xxx  
beas 9.0-003-xxx-xxx
End of 2014
MSSQL
SAP 9.0
beas 8.8-xxx-xxx-xxx
beas 9.0-00c-xxx-xxx
Until end of support for SAP 9.0
MSSQL
SAP 9.1
beas 9.1-004-xxx-xxx
beas 9.1-004-xxx-xxx

### Data base Compatibility
Al MSSQL- and HANA-Versions are supported, which are supported by SAP Business One

### Windows-OS
By server and client all Windows versions are supported, which are supported by SAP Business One

### Functional Compatibility
SAP Business One - Version
SAP Business One - Function
Compatibility
SAP 8.82
Bin location management
Currently it is not planned to support SAP Business One bin location management, because beas - bin location management offers a lot of additional functions
beas has its own bin location management with extended functionality compared to the SAP Business One function. To integrate both functions is unfortunately impossible. A parallele user is possible but not recommended. 
See Configuration wizard - Warehouse management
SAP 9.1
Production, Resources
beas - resource administration and the production module offer much more functions. That why, SAP-B1 Production and resource administration are not supported (function overridden by beas production)
SAP 9.1
Project management
beas provides an extended project management. SAP Business One offers an extended project management from 9.1 Russian version.
We will check, how these two systems can be integrated.
SAP x
Material requirement planning
SAP Business One-MRP is overridden by beas - MRP, because beas provides an extended functionality.
See Material requirement planning
SAP x
Inventory
SAP Business One inventory is overridden by beas - inventory, because this offers an extended functionality.
SAP 7.x
Human resources
Personnel administration introduced with SAP Business One 7 has been synchronized withbeas
SAP x
Crystal Reports
beas uses Crystal 11 Viewer, which is installed automatically. If a Crystal document is printed with beas, only Crystal 11 functions are supported. No compatibility issues have been reported so far with the current version of Crystal.
SAP 9.0
Purchase requests
beas has its own system of purchase requests, including additional features. Purchase request of SAP Business One are considered by MRP. No more functionality for SAP Business One - purchase requests.
SAP 9.0
Cancellation of sales documents
SAP Business One introduced the feature "cancellation" for sales documents. It is important to enter always positive quantities (field "quantity") even if the actual quantity is negative. Customized extensions need an adaptation. Various sales reports delivered until version beas 2009 need to be reviewed. They are no more supported.
 
 
 
28.5.2014

---
返回 [[上层|Introduction]]