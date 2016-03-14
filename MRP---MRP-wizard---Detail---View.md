## 视图

---

Navigation: MRP > MRP Wizard > Detail:
View
No contents entries on this page 
Contents
Material requirement planning
  MRP wizard
      Planning scenarios
          Detail
              Pegging and replenishment
              Breakdown replenishment
              Inventory
              Forecast
              Resources
              Computation
              View
              Authorizations
 
 
 
Settings, affecting the view of the order recommendation
 
Peggings
Field
Meaning
User field Text 1...4
Enter designation of user fields
User field 1...4
Define user field 1 to 4
By default BEAS_MRP_DETAIL.USER1..4 is displayed, it can be replaced by a SQL-Statement. The fields need to be make visible in Window settings
 
There are links to BEAS_MRP_DETAIL, OITM, RDR1
Return: returned value needs to be of type Varchar or Char. Max. 50 characters. Other field types need to be converted with CAST or CONVERT into VARCHAR.
 
Note on HANA-SYNTAX:
Instead of " please use ` : instead of "RDR1"."FreeTxt" please `RDR1`.`FreeTxt`. Quotation marks are cut in setup program.
 
Example:
 
RDR1.Description shows the original description from sales order.
Important: In this table all kinds of peggings and replenishments are displayed. Only in sales orders, the description is shown.
 
Type is given in field "BEAS_MRP_DETAIL"."TYP"
 
Maximum length of entry field: 255 Zeichen
Maximum length of result field: 50 Zeichen
 
(beas9.0-004-003. Field BEAS_MRP.USERFIELD1..4)
 
---

返回 [[主页|Home]]

