## 客户端安装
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

help-hinweisOnly has to be performed on initial installation
 
The current DI API must be installed. If a SAP Business One 64-bit client is installed, the 32 bit Di-Api is nevertheless required.
 
Start the installer
You can find the installation files at the following path:
\\(servername)\b1_shr\clients\beas software\clientsetup.exe
 
 
clientinstaller
 
Once you have launched clientupdate.exe or it has been launched automatically by the server installer, the connection to the server, the SAP Business One version, the DI API version and the report viewer version are all checked. If the connection to the server fails, please check the server, user and passwords.
When the connection has been established successfully, click on "Start Update/Installation".
If the report viewer is not yet installed on your client, this will be installed automatically also.
 
NOTE
If you run into problems during the installation:
- UAC (User Account Control Settings) switch to "never"
- Logon as administrator
 
linktraining
See: Preparation before installation
 
Update
Once a new beas version is available on the server, the update starts automatically the next time the client is launched.
If the update fails, please check the settings on the client.
You can find these in the beas login screen. Click on the "Option" button and check the entry and "Program Server"
 
ODBC-Driver
beas needs a ODBC-driver named "beas_sap", which is created automatically. It uses SQLSRV32.DLL. Native drivers such as SQLNCLI11.DLL are not completely supported and may lead to program errors.
 
Terminal server
If beas is installed on a terminal server, please make sure, the environment variable %temp% relates to a folder, which is not deleted at logoff.
 
 
See: [[beas 安装|beas installation]]

---
返回 [[上层|Installation Instructions]]