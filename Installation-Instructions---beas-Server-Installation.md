## beas 服务端安装
---

- [[硬件需求|Installation > Hardware requirements]]
- [[beas 服务端安装|Installation > beas Server Installation]]
- [[客户端安装|Installation > Client installation]]
- [[SBO Add-on安装|Installation > Add-on installation]]
- [[beas 安装|Installation > beas installation]]
- [[卸载 beas|Installation > Uninstall beas]]
- [[安装培训数据库|Installation > Installation of the training database]]
- [[新建数据库|Installation > Creating a new database]]
- [[安装 beas 更新|Installation > Installing a beas update]]
- [[BETA 版本|Installation > BETA version]]
- [[调整和设置|Installation > Adjustment and setup]]

---

### 安装服务端
 
从 [www.beas-support.com](www.beas-support.com) 下载服务端, 需要在服务平台上注册账号 

|||
|---|---|
|Installation CD|cdserver.zip 包含 Server 和 Client 安装 <br>- Crystal viewer <br> 仅需安装一次.|

以管理员角色解压目录并执行 setup.exe
 
linktraining
参见: 安装前准备

可以从服务平台下载演示数据库 (SAP Business One 8.8x).
 
 
输入正确的服务器名称 (图片中的服务器名称应该替换成你自己的). 然后在"DB - User"输入数据库管理员, 在"DB - Password" 输入密码. 点击 "Connect". 系统检查服务器是否有效, 已安装的 SAP Business One 和 beas 版本. 你应该根据这些信息, 选择正确的 beas 版本来安装.
 
help-achtungCaution:
 
确认你的防火墙已配置正确. beas 总会在网络文件夹搜索更新. 若是一台本地 PC, 为了避免更新时发生错误, 必须输入正确的路径.
 
若连接失败, 首先检查是否有输入错误. 如果仍然没有解决, 尝试重新安装 ODBC 驱动.
 
help-hinweisNote:
 
"(local)" 不可作为服务器名称.
点击 " Start/Update Installation" 开始 beas 服务端安装. 客户端安装随后会自动开始
 
 
参见: [[beas 安装|Installation Instructions > beas installation]]

---
返回 [[上层|Installation Instructions]]