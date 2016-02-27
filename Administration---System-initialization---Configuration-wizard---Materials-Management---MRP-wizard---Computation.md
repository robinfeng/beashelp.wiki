### 计算

---

- [[预测|Administration > System initialization > Configuration wizard > Materials Management > MRP wizard > Computation > Forecast]]

---

Field
Description
Average delivery time
If a delivery date is specified in the customer order or in the reserve invoice, the requirement is somewhat earlier as the delivery date must be considered. Here you can specify in work days how many work days the average delivery takes. The MRP run always displays the required date calculated in this way, not the delivery date.
This setting is also considered creating work orders from sales orders.
Lead time security
Required date - calculation: In addition to the lead time - number of calendar days which should be subtracted
See Compute order recommendation date
Goods receipt idle time in workdays
Compute the purchase date for purchase parts: entered number of days is subtracted from the previously computed date of purchase. (period between goods receipt and availability of the goods)
See Compute order recommendation date
Priority control
Defines the direction for priority control.
In the item master, a priority can be stored for each item. In the MRP view, items can then be sorted by priority. This defines whether a high number has a higher priority and a low number has a lower priority. Assemblies pass on their priority to the necessary materials.
 
The priority stored in customer order overrides the priority in master data.
See
Customer order - Priority
Order recommendation list
Calculate external operation
Calculates the external services required for customer orders.
hmtoggle_plus1	Calculates the external service required for sales orders
 
 
---

返回 [[主页|Home]]