## beas 服务端安装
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

### Server installer
 
Download the installation CD from www.beas-support.com. To get access, you need to register in service portal
 
 
Installation CD
cdserver.zip contains Server and Client installer
- Crystal viewer
This needs to be installed only once.
 
Unzip the directory and launch setup.exe
Start as Administrator
 
linktraining
See: Preparation before installation
 
 
The Demo- database (for SAP Business One 8.8x) you can download from our service portal.
 
 
Enter the correct server name (the server name in the image is not your server name. This differs for every installation). Then you must enter the database administrator for "DB - User" and the corresponding password for "DB - Password". Now click on "Connect". The system checks whether the server is activated, and which SAP Business One and which beas version is installed. Depending on the version, you also have the option of selecting which beas version you would like to install.
 
help-achtungCaution:
 
Ensure that your firewall is correctly configured. beas always searches for the update in a network folder. If the user is at a local PC, the path may have to be entered subsequently in order to avoid error messages when updating.
 
If the connection fails, first check that the data entered is correct. If it does not work after that, the ODBC driver may have to be installed.
 
help-hinweisNote:
 
"(local)" is not accepted as a server name.
Click on " Start/Update Installation" to start the beas server installation. The client installation starts automatically afterwards
 
 
See: [[beas 安装|beas installation]]

---
返回 [[上层|Installation Instructions]]