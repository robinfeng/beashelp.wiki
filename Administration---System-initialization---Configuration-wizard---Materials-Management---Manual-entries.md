### 手工收发货

---

|字段|描述|
|---|---|
|采购物料记账价格|定义采购收货时的物料价格 <br>(若为标准成本法则不可配置)|
|厂内生产件记账价格|定义装配件收货时的物料价格 <br>(若为标准成本法则不可配置)|
|允许无价格记账|此选项确定是否允许 0 价格物料收货|
|当小于最小数量|此选项确定当小于最小数量时的行为<br>选项: 不警告 / 警告 / 阻止|
|库存按仓库管理|此选项确定是否按仓库管理库存 (最低库存, 最高库存). 仅在新建物料时有效, 仍然可以修改单个物料的相关设置.|
|在业务伙伴间的库存转移|可选: 选择一个业务伙伴(默认: 空白)|

#### 会计科目设置
 
与物料管理相关, 手工发货和手工收货
参考 "技术完成" 或 "手工". 生产过账, 总是使用 WIP 会计科目

|名称|描述|
|---|---|
|手工收货|Relates to postings with the reference "Manual"<br>G/L account for material credit. Default: "Inventory offset - Increase account|
|手工发货|Relates to postings with the reference "Manual"<br>G/L account for material debit. Default: Inventory offset - Decrease|
|调整入库|Relates to postings with the reference "Correction"<br>G/L account for material receipt. Default: "Inventory offset - Increase account|
|调整出库|Relates to postings with the reference "Correction"<br>G/L account for material issue. Default: "Inventory offset - Decrease|

参见
Manual entries
Valuation of assemblies (Setup Wizard)
Valuation of assemblies (Concepts)

---

返回 [[主页|Home]]