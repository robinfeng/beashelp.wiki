## 打印和报表设置
---

- [[语言|Administration > System initialization > Configuration wizard > Administration > Language]]
- [[视图|Administration > System initialization > Configuration wizard > Administration > View]]
- [[打印和报表设置|Administration > System initialization > Configuration wizard > Administration > Print and report settings]]
- [[其它设置|Administration > System initialization > Configuration wizard > Administration > Further setup]]
- [[激活模块|Administration > System initialization > Configuration wizard > Administration > Modules to be activated]]

---

### 打印和报表设置
|名称|描述|
|---|---|
|Microsoft Word 模版文件夹|Specifies the path where  Word documents are filed. If emails and faxes are created using the  SAP Business One messaging system, this must be a released directory accessible by all.|
|Microsoft excel 模版文件夹|Specifies the path where Excel documents are filed. If emails and faxes are created using the  SAP Business One messaging system, this must be a released directory accessible by all.|
|图片文件夹|enter path to pictures folder|
|附件文件夹|enter path to attachments folder|
|页眉|free text field: enter a header|
|报表模版|The window for editing reports opens when you click on the "Edit" button.|
 
### 打印水晶报表
beas 支持 Crystal 的单据打印. 详细信息参见 Crystal

|名称|描述|
|---|---|
|用水晶报表打印 B1 单据|单据可单独显示为一个 beas 程序, 且增强运行的稳定性.<br>单据通过水晶报表的 <%PFAD BENUTZERVERWALTUNG%> - 功能打印. <br>优点: 简化单据创建步骤, 可用 API 实现多语言报表.<br>参见 Report settings, Macros, Crystal, b1documentgenerate|
|不要删除 beas_document_xxx|若启用此选项,在 beas_document_header/line 中的记录将在 3 天后删除.<br>重要: 这样的话, 在 Crystal 单据中的 BEAS_DOCUMENT_HEADER.ID 需要定义为参数.<br>参见 Crystal, b1documentgenerate|
|使用水晶报表内部浏览器|在 Crystal Reports 内创建的单据,打开一个单独的浏览器. 若单据输出至 SAP 界面, 可能不太稳定.<br>若禁用此选项, 使用安装在此 PC 上的 PDF 阅读器预览此 PDF 文档. 建议使用此选项.|
 
### E-mail
|名称|描述|
|---|---|
|标准 E-mail 发送|Indicates the technology used to send emails.<br>参见<br>Email-Client-Types<br>User EMail Setup<br>Printing and report settings|
|默认 E-mail 账户|打开 E-mail 账户设置: 服务器地址, SMTP 端口, SSL, 密码等.｜

---

返回 [[主页|Home]]