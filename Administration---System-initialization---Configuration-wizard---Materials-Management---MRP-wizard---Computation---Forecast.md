### 预测

---

Options for computing forecasts. Affects the order recommendation report.
 
See
Configuration wizard - Forecast
Forecast (SAP)
Planning scenarios - Planning
Planning scenarios - Detail - Forecasts
MPS
 
Field
Description
Forecast consider
based on SAP Business One standard: low priority in requirement coverage calculation customer orders are subtracted
1.	Consider requirement from the past in following settings
2.	Offset against existing customer orders
3.	Requirement coverage is calculated with lower priority than customer orders
 
like planned customer order: same priority in requirement coverage calculation like customer orders. Issues of customer orders are not subtracted, forecasts from the past are always considered.
 
1.	Consider requirement from the past
2.	Offset against existing customer orders, if "consume forecast quantity" was not disabled in sales order line
3.	Requirement coverage is calculated with the same priority like customer orders
 
Choosing this option hides all additional options for the forecast calculation, because these have no  consequence anymore. If in an older version of beas at special forecasts "all" was entered, this is now interpreted as "like customer order"
 
Note:
If in sales order, the switch "consume forecast quantity" was disabled, there will be no offset against existing customer orders.
Pre call time for forecasts:
An average delivery time can also be specified in work days for forecasts.
Requirement in the period
Descending:
Forecasts in the current month are calculated to the day, i.e. the full requirement only exists at the start of the month and is reduced with each day. Example: 100 pieces, in the middle of the month only 50 pieces are planned for the rest of the month.
Constant:
Forecasts in the current month apply for the entire month, i.e. the full quantity is also scheduled at the end of the current month.
Consider past
Open sales orders in the past are offset against forecasts.
Consider delivered customer orders
Consider partially delivered or fully delivered sales orders in the current period.
Consumption method
The customer orders are deducted from the forecasts. The behavior is configured here.
 
Total time range:
The planned requirement is first deducted from the oldest forecast (backward – forward) The entire time range applies. 
Definable time range:
The behavior can be further configured. The options "Direction", "Days Backward" and "Days Forward" are shown for this purpose. Depending on the direction specified, the customer order quantity is deducted from either the first or last forecast. Only the "Customer order delivery date" period less the number of calendar days (forward and backward) is considered. For the time range, an average delivery time is not deducted from the delivery date or the forecast requirement date.
The setting is configured using SAP - Administration – System Initialization – General Settings – Inventory – Planning
Activated "Consumption forecast" means "Definable time range"
Deactivated "Consumption forecast" means "Entire time range"
This behavior can be deactivated by specifying the forecasts, and therefore solved in a different way than in SAP.
Direction
Specifies the direction in which the forecasts should be reduced. Only visible if consumption method was activated as "Definable time range".
Days forward, days backward
Specifies the period from the delivery date of the customer order during which the forecasts should be reduced. Only visible if consumption method was activated as "Definable time range".

---

返回 [[主页|Home]]