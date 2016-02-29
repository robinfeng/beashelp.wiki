### 预测

---

预测计算的选项. 影响订单建议报表.
 
See
Configuration wizard - Forecast
Forecast (SAP)
Planning scenarios - Planning
Planning scenarios - Detail - Forecasts
MPS

|字段|描述|
|---|---|
|预测考虑|**SAP Business One 标准**: low priority in requirement coverage calculation customer orders are subtracted <br>1.	Consider requirement from the past in following settings<br>2.	Offset against existing customer orders<br>3.	Requirement coverage is calculated with lower priority than customer orders<br>**视同计划客户订单**: same priority in requirement coverage calculation like customer orders. Issues of customer orders are not subtracted, forecasts from the past are always considered.<br>1.	Consider requirement from the past<br>2.	Offset against existing customer orders, if "consume forecast quantity" was not disabled in sales order line<br>3.	Requirement coverage is calculated with the same priority like customer orders<br>Choosing this option hides all additional options for the forecast calculation, because these have no  consequence anymore. If in an older version of beas at special forecasts "all" was entered, this is now interpreted as "like customer order"<br>*说明*:<br>If in sales order, the switch "consume forecast quantity" was disabled, there will be no offset against existing customer orders.|
|Pre call time for forecasts:|An average delivery time can also be specified in work days for forecasts.|
|在期间内的需求|**递减**:<br>Forecasts in the current month are calculated to the day, i.e. the full requirement only exists at the start of the month and is reduced with each day. Example: 100 pieces, in the middle of the month only 50 pieces are planned for the rest of the month.<br>**持续**:<br>Forecasts in the current month apply for the entire month, i.e. the full quantity is also scheduled at the end of the current month.|
|考虑过去|Open sales orders in the past are offset against forecasts.|
|考虑已交货的销售订单|Consider partially delivered or fully delivered sales orders in the current period.|
|消耗方式|The customer orders are deducted from the forecasts. The behavior is configured here.<br>**全部时间范围**:<br>The planned requirement is first deducted from the oldest forecast (backward – forward) The entire time range applies. <br>**预定时间范围**:<br>The behavior can be further configured. The options "Direction", "Days Backward" and "Days Forward" are shown for this purpose. Depending on the direction specified, the customer order quantity is deducted from either the first or last forecast. Only the "Customer order delivery date" period less the number of calendar days (forward and backward) is considered. For the time range, an average delivery time is not deducted from the delivery date or the forecast requirement date.<br>The setting is configured using SAP - Administration – System Initialization – General Settings – Inventory – Planning<br>Activated "Consumption forecast" means "Definable time range"<br>Deactivated "Consumption forecast" means "Entire time range"<br>This behavior can be deactivated by specifying the forecasts, and therefore solved in a different way than in SAP.|
|方向|Specifies the direction in which the forecasts should be reduced. Only visible if consumption method was activated as "Definable time range".|
|前推天数, 后推天数|Specifies the period from the delivery date of the customer order during which the forecasts should be reduced. Only visible if consumption method was activated as "Definable time range".|

---

返回 [[主页|Home]]