## 脚本

---

- [[脚本前期计算|Administration > Setup > Precalculation > Calculation schema > Calculation objects > Scripting > Scripting Pre-calculation]]
- [[脚本后期计算|Administration > Setup > Precalculation > Calculation schema > Calculation objects > Scripting > Scripting Post-calculation]]

---

With scripts you can change various Calculation objects, or make them programmable. In these you can determine the surcharges or designation using MSSQL, VB, Java or beas-Script or all of them.
 
Therefore, set up the following in Calculation object
 
Type = Surcharge
Reference = Script
Script = script to be executed. Click the selection icon tool-auswahl to open a list of available scripts. You can view, edit and add scripts here.
 
Note:
Because Pre-calculation and Post-calculation are very different from each other, no script can be used for both of them. You need to define separate scripts.
(Scripting for Post-calculation is available from beas9.1-004-064-000)
 
See
Scripting Pre-calculation
Scripting Post-calculation
 
 
Please consider for batch-calculations, that only fields relevant for calculation are filled: that means drawing number, designation additional identifier and other fields are not filled.
 
---

返回 [[主页|Home]]