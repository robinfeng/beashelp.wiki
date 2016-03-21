## 需要 SAP B1 权限

---

beas 的许多功能使用 SAP Business One DI-API. 很多时候需要运行 DI-API 授权验证. 比如, 工时反馈创建日记账分录. 因此, 用户需要 "创建日记账"权限.
若该用户有所有 beas 功能, 以下也是允许的:

* 从 SAP B1 9.1 版本之后
用户需要以下的授权

*Administration - System initialization - Authorization - General Authorizations*
选择职员或授权组
*General Authorizations* - 最后一个 *"Disable DI-API-Authorization"* 设置为 "完全权限"

* 直到 SAP B1 Version 9.0
1.	该用户需要以下权限: 物料编辑, 日记账分录, 物料过账等. 为了简化, 建议授予其所有权限.
 
2.	该用户至少需要一个 "Limited Logistics User" 许可证或 "Professional User" 许可证
 
3.	在 SAP Business One 中登录此用户, 在菜单栏点击 "Form settings" 或选择 "EXTRA" 表格设置, 并反选所有此用户不能操作的功能. 参见 Form settings
 
因为 SAP 将在 9.1 版本修正此问题. 将从某一个补丁后 DI-API 不再考虑 SAP 授权.
 
As of 28.3.2014
 
See Terminal

