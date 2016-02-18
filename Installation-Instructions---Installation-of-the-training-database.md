## 安装培训数据库
---

- [[硬件需求|Hardware requirements]]
- [[beas 服务端安装|beas Server Installation]]
- [[客户端安装|Client installation]]
- [[SBO Add-on安装|Add-on installation]]
- [[beas 安装|beas installation]]
- [[卸载 beas|Uninstall beas]]
- [[安装培训数据库|Installation of the training database]]
- [[新建数据库|Creating a new database]]
- [[安装 beas 更新|Installing a beas update]]
- [[BETA 版本|BETA version]]
- [[调整和设置|Adjustment and setup]]

---

Download a database suitable for your MS SQL server from our service portal. We recommend installing the database with beas on the server. Extract the database. If you are using a virtual machine, the database needs to be saved in a folder, which can be accessed from the VM.
 
1. Start MS SQL Server
2. Click on  "Connect" then select "Data bases"
3. Right click - "Restore database" Select as source from "from data medium" and the path to the downloaded database (filename trainingbeas.bak or similar) The data base name needs to begin with a letter.
4. Select the fitting name from "to database" in the upper area ( Training beas or similar).
5. Click on start.
6. If the program asks to do a backup of the database after restoring it, do so.
7. Start SAP Business One. Click on "Change Company" and "Refresh"
8. The training data base is displayed. Logon with manager/manager

---
返回 [[上层|Installation Instructions]]