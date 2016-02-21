## 客户端安装
---

- [[硬件需求|Installation instructions > Hardware requirements]]
- [[beas 服务端安装|Installation instructions > beas Server Installation]]
- [[客户端安装|Installation instructions > Client installation]]
- [[SBO Add-on安装|Installation instructions > Add-on installation]]
- [[beas 安装|Installation instructions > beas installation]]
- [[卸载 beas|Installation instructions > Uninstall beas]]
- [[安装培训数据库|Installation instructions > Installation of the training database]]
- [[新建数据库|Installation instructions > Creating a new database]]
- [[安装 beas 更新|Installation instructions > Installing a beas update]]
- [[BETA 版本|Installation instructions > BETA version]]
- [[调整和设置|Installation instructions > Adjustment and setup]]

---

help-hinweisOnly 第一次安装时必须执行的步骤
 
首先要安装正确的 DI API. 如果安装的是 SAP Business One 64 位客户端, 仍然需要安装 32 位 DI-API.
 
开始安装
在以下路径找到安装文件:
\\(servername)\b1_shr\clients\beas software\clientsetup.exe
 
 
客户端安装
 
当手工执行 clientupdate.exe 或在服务端安装后自动执行时, 链接的服务器, SAP Business One 版本, DI API 版本和 report viewer 版本都已经验证成功. 如果服务器链接失败, 请确认服务器名称, 用户和密码.
当成功建立链接后, 点击 "Start Update/Installation".
如果这台客户端没有安装 report viewer, 它会被自动安装.
 
**注意**
如果安装时遇到问题:
- 将 Windows 的 UAC (用户账号控制设置User Account Control Settings) 切换为 "never"
- 以管理员账号登录
 
linktraining
参见: 安装前准备
 
更新
当服务器安装了新的 beas 版本, 客户端下次启动时会执行自动更新.
如果更新失败, 请检查客户端的设置.
在 beas 登录界面. 点击 "Option" 按钮检查 "Program Server" 及其它信息
 
ODBC-驱动
beas 需要一个 "beas_sap" ODBC 驱动, 它会被自动安装. 它使用 SQLSRV32.DLL. 它不兼容 Native 驱动 (SQLNCLI11.DLL).
 
终端服务
如果 beas 安装在终端服务器上, 请确认环境变量 %temp% 指向的文件夹未被删除或注销.
 
 
See: [[beas 安装|Installation instructions > beas installation]]

---
返回 [[上层|Installation Instructions]]