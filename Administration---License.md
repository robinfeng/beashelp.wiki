## 许可证
---

- [[订购一个许可证|Administration > License > Ordering a license]]
- [[激活一个许可证|Administration > License > Activating a license]]
- [[许可证站点|Administration > License > License stations]]
- [[激活模块|Administration > License > Activate modules]]
- [[服务器变更|Administration > License > Server replacement]]

---

beas 有自己的许可证系统, 部分模块的许可证按每用户计算，部分按每工作站计算.

许可证类型包括:

+ 演示许可证 (Demo)
提供合作伙伴的演示许可证, 包含了 beas 的全部功能(演示模式, 仅允许一个用户登录). 一个合作伙伴可以为她的员工申请多个许可证. 单个许可证的有效期为 6 周, 每 6 周可申请延期.

+ 临时许可证
客户配置的第一个许可证 (beas 模块, 用户数或工作站数). 在德国的有效期为 6 周, 其它国家为 10 周. beas 要求在该许可证到期前收到全部许可证的款项.

+ 客户正式许可证
按客户配置的最终许可证.
 
一个许可证允许一个用户登录. 该许可证位于 SQL 服务器. 用户可以同时登录一个工作站的多个数据库, 同一个 SQL 服务器. 用户可以在一个工作站的相同数据库上登录多次.
 
不可能做到:
- 用一个用户名登录到 2 个不同的工作站或终端
- 登录到一个没有 beas 许可证的 SQL 服务器. 建议使用演示许可证.

与 SAP Business One 不同, beas 不需设置一台独立的许可证服务器.
 
说明:
现在, 许可证管理不完全匹配价目表. 不是所有模块都检查许可证管理. 然而, 所有模块必须有正确的许可证, 不久后许可证管理将会扩展. 如果客户没有全模块的许可证, 有可能会在升级更新后某个模块不可用.

---

返回 [[上层|Administration]]