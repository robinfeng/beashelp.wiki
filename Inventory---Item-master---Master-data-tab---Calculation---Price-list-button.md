## 价格清单按钮

---

Navigation: Inventory > Item master > Master Data tab > Calculation:
Price List button
No contents entries on this page 
Contents
beas has an item-related price list view but conforms to the price lists and special price of SAP.
beas does not support price lists dependent on other price lists.
beas also allows prices to be input in purchasing UoM or warehouse units for prices.
 
Field Description
Field
Description
Price List
Name of price list
Basic price list
Reference or basic price list. Not supported by beas. Warning: Not every scenario is permitted in SAP either.
Price
Price as per price list
Currency
Currency
Manual
Price is maintained manually (no dependency on other price lists)
 
Price input is deactivated by default and can be activated using the window settings.
 
Price Time Discounts button
Extended provides access to the extended price list, which is structured in two levels:
1. Time discounts - Price
2. Within the valuation period of the time discount, the quantity discounts
see: SAP - Manage Time and Quantity Discounts
 
The extension can only be called if the price was specified in the price list.
 
Time discounts
The time range, discount and price in warehouse units are displayed here by default.
Input / change options can be activated using the window settings. Templates are supported
The price can also be input in purchase and sales UoM.
As SAP does not support these units, beas uses the units of conversion here, i.e. if the price is changed in sales UoM, the price is actually converted into warehouse units.
 
Field
Description
Item
Time discount for items
Customer
Special price list for customer (here, always * followed by the price list number. This cannot be changed here.
Price list no.
Number of the price list
Line no.
Line number time discount
From date
Validity period
To Date
Validity period
Discount
Discount in % in relation to the price as per price list (automatically calculated if the price is entered
Price
Price for this time range in warehouse units
Currency
Currency of the price
Sales Price
Price in sales UoM. If changed, the price per warehouse unit and price per purchase UoM is calculated automatically.
Sales UoM
Display of sales UoM incl. conversion factor and currency (e.g.: EUR per 5000 Pcs.)
Unit
Sales UoM
Factor
Sales UoM - warehouse unit conversion factor
Purchase Price
Price in purchase UoM. If changed, the price per warehouse unit and price per purchase UoM is calculated automatically.
Unit
Purchase UoM
Factor
Purchase UoM - warehouse unit conversion factor
Default price
Price in price list
 
Quantity discounts
Quantity discounts can be stored for a time discount range. Special features: Quantities and prices can also be specified in sales and purchase UoM. These are automatically converted into the other units. Only the warehouse unit is ever stored.
Field
Description
Item
Time discount for items
Customer
Special price list for customer (here, always * followed by the price list number. This cannot be changed here.
Price list no.
Number of the price list
Line no.
Line number time discount
From date
Validity period
To Date
Validity period
Scale
Price valid from quantity (in warehouse units)
Discount
Discount in % in relation to the price as per price list (automatically calculated if the price is entered
Price
Price for this time range in warehouse units
Currency
Currency of the price
Scale - sales
Price for this time range in sales UoM
Sales Price
Price in sales UoM. If changed, the price per warehouse unit and price per purchase UoM is calculated automatically.
Sales UoM
Display of sales UoM incl. conversion factor and currency (e.g.: EUR per 5000 Pcs.)
Unit
Sales UoM
Factor
Sales UoM - warehouse unit conversion factor
Scale - purchase
Price for this time range in purchase UoM
Purchase Price
Price in purchase UoM. If changed, the price per warehouse unit and price per purchase UoM is calculated automatically.
Unit
Purchase UoM
Factor
Purchase UoM - warehouse unit conversion factor
Default price
Price in price list
 
back to calculation tab
 
 
---

返回 [[主页|Home]]