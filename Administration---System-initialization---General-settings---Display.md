## 显示
---

设置说明

|项目|说明|
|---|---|
|语言|beas does not support all SAP Business One languages. See the language table of beas to set up which language to be used.<br>See Languages <br> For document printing there are extended features available.<br>See Date- and time format|
|设计|支持所有设置|
|"清单"窗口的行数|Option not supported. Please use setting in Configuration wizard - System|
|快捷分段分隔符|Account segment separator is not supported in beas - view. As separator, always "-" is used.|

|项目|说明|
|---|---|
|Decimal places (0...6)|beas supports own units of measure, per unit, the number of decimals can be set up separately. Units "quantity" are affected. This only refers to display, not to rounding. <br> beas works always with 6 digits. All units except quantities are displayed with the number of digits set up in SAP Business One. It is always calculated with 6 digits. <br> All values, transferred to SAP Business One are rounded by SAP Business One - rules. <br> See units of measure|
|Separator|Option not supported by beas. Always, Windows regional settings are used. <br> For document printing the separator can be set up per country. <br> See Date- and time format|
|Separator for thousand|Option not supported. See "separators"|
|Display currency on the right side|Option not supported in beas - views|

---
返回 [[主页|Home]]