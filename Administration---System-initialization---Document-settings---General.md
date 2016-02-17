## 常规
---

|项目|说明|
|---|---|
|Reaction to inflow/outflow of stock outside the defined area|Supported. Note:<br>beas works using SAP Business One - Standard-Transactions, negative effect is possible: for example if a minimum stock is defined and you try to correct the inventory to 0 during stocktaking, the process may be blocked due to this setting.|
|Block negative inventory|Supported, because beas works with SAP Business One - Standard-Transactions.<br>Note: beas requires correct inventory. Many functions like order recommendation, bin location management, batch administration, reservation system etc. can only work correctly if there is no negative stock. That why negative inventory needs to be blocked.|
|Use warehouse address|支持|
|Inventory control by warehouse|支持|

---
返回 [[主页|Home]]