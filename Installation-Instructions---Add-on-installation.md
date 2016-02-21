## SBO Add-on安装
---

- [[硬件需求|Installation Instructions > Hardware requirements]]
- [[beas 服务端安装|Installation Instructions > beas Server Installation]]
- [[客户端安装|Installation Instructions > Client installation]]
- [[SBO Add-on安装|Installation Instructions > Add-on installation]]
- [[beas 安装|Installation Instructions > beas installation]]
- [[卸载 beas|Installation Instructions > Uninstall beas]]
- [[安装培训数据库|Installation Instructions > Installation of the training database]]
- [[新建数据库|Installation Instructions > Creating a new database]]
- [[安装 beas 更新|Installation Instructions > Installing a beas update]]
- [[BETA 版本|Installation Instructions > BETA version]]
- [[调整和设置|Installation Instructions > Adjustment and setup]]

---

执行 SAP Business One 和注册 beas Add-on. 路径: Administration - Add-ons - Add-on Administration.
 
beas 需要位于右边的第一个位置.
注册 Addon: 在注册字段, 输入 "Addoninstaller.ard" 的路径. 此文件位于你下载的 cd 安装包.
cdpatchx.x-yyy-yyy-yyy.zip/cd/addon/addoninstaller.ard
文件会被复制到以下目录: ...\sbo_shr\beas\beasguiinstaller o \b1_shr\beas\beasguiinstaller
 
 
 
在 SAP Add-On-Administration 窗口的重要设置
beas AddOn 必须位于第一个位置, 确认其它 AddOns 不会禁用 beas 功能.
注意: The add-on installed here is simply a connector to beas, i.e. when upgrading beas the add-on itself does not have to be updated. The installation process for the add-on therefore only has to be executed once.
 
64 位客户端注意:
beas 也需要安装 32 位 DI-API.
不要同时安装 SAP Business One 32 位和 64 位客户端.
 
参见: [[beas 安装|Installation Instructions > beas installation]]

---
返回 [[上层|Installation Instructions]]