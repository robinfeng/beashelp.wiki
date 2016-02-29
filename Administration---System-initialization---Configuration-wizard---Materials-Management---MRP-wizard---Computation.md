### 计算

---

- [[预测|Administration > System initialization > Configuration wizard > Materials Management > MRP wizard > Computation > Forecast]]

---

|字段|描述|
|---|---|
|平均交货时间|如果销售订单或预留发票指定了交货日期, the requirement is somewhat earlier as the delivery date must be considered. Here you can specify in work days how many work days the average delivery takes. The MRP run always displays the required date calculated in this way, not the delivery date.<br>此设置也会在执行"销售订单vs生产工单"时被考虑.|
|安全提前期|Required date - calculation: In addition to the lead time - number of calendar days which should be subtracted<br>See Compute order recommendation date|
|采购收货等待时间(工作日)|Compute the purchase date for purchase parts: entered number of days is subtracted from the previously computed date of purchase. (period between goods receipt and availability of the goods)<br>See Compute order recommendation date|
|优先级控制|Defines the direction for priority control.<br>In the item master, a priority can be stored for each item. In the MRP view, items can then be sorted by priority. This defines whether a high number has a higher priority and a low number has a lower priority. Assemblies pass on their priority to the necessary materials.<br>The priority stored in customer order overrides the priority in master data.<br>参见<br>Customer order - Priority<br>Order recommendation list|
|计算委外加工|计算销售订单委外加工的需求.<br>Calculates the external service required for sales orders<br>此选项默认不激活.<br>*警告*: 此功能出于兼容原因, 不建议激活. If active, you can call up the List of external services in the list of planning scenarios.|
 
 
---

返回 [[主页|Home]]