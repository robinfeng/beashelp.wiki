## SBO Add-on安装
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
Launch SAP Business One and register the beas add-on. To do this go to Administration - Add-ons - Add-on Administration.
 
beas needs to be entered to the first position in the list at the right side.
Register Addon: enter the path to the file "Addoninstaller.ard" into the registration field in SAP Business One . This file is on your installation cd or in the package you have downloaded.
cdpatchx.x-yyy-yyy-yyy.zip/cd/addon/addoninstaller.ard
Files are copied to you server into the directory...\sbo_shr\beas\beasguiinstaller o \b1_shr\beas\beasguiinstaller
 
 
 
Important settings in SAP Add-On-Administration window
beas AddOn must be on first position, to make sure other AddOns do not disable beas functions.
Note: The add-on installed here is simply a connector to beas, i.e. when upgrading beas the add-on itself does not have to be updated. The installation process for the add-on therefore only has to be executed once.
 
Note on 64-Bit-Clients:
beas requires additionally the 32-Bit DI-API.
Do not install the SAP Business One 32-Bit and 64-Bit version in parallel.
 
See: [[beas 安装|beas installation]]

---
返回 [[上层|Installation Instructions]]