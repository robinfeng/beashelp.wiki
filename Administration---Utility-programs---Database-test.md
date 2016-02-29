### 数据测试

---

- [[归档数据|Administration > Utility programs > Database test > Archive data]]


数据测试包含以下功能:

|功能|描述|
|---|---|
|查看当前登录用户|显示当前登录到 SQL 数据库服务器的用户.<br>注意: HANA 版本不可用|
|数据检查,导入默认设置 (简短测试)|检查表的内容, 确认相关设置和内容是否正确. 当升级到一个新的版本或修订时, 系统会自动执行此检查, 也可通过 *Administration Utility programs - Data Check* 手工执行. 更多信息, 参见 [[数据检查|Administration > Utility programs > Data check]].<br> 导入的默认设置包含, 字段的默认设置, 标准报表, 终端和 WEB 程序. 用户自定义设置不会受其影响.|
|数据库: 检查表|Data base: check tables<br>Another component of the upgrade or setup process. The system checks whether the tables and UDFs used by beas are present.<br>Missing tables or UDFs are automatically created.<br>beas does not work with UDTs (SAP Business One User Defined Tables), but instead creates all tables directly with the prefix "beas_" an.<br>If beas tables have been extended manually, the extension is NOT removed.<br>The structure of all tables is defined in the db.ini file.<br>If you have created a customer-specific db.ini of your own and stored this in the project directory, this will also be executed during the database test. see Customer-specific adaptations <br>After a SAP Business One database test (upgrade) or a change to the data structure (creation of further UDFs in SAP), the beas database test must be performed so that the beas tables can be adapted.<br>"删除不使用的字段" 选项<br>Some table columns are not longer needed as they have been replaced by new columns and are no longer supported by beas . If the option is set, all table columns previously supported by beas and now no longer needed are removed.<br>当发生问题 参见 [[数据检查时的错误|SBO menu help > Self-help > Errors in data check]]<br>db.ini 设置 参见 [[db.ini结构|http://www.beascloud.net/docs/help/beasscript/index.html?aufbau_der_db_ini.htm]]<br>表结构文档 参见 [[PDF Dokument|https://beasgroupag.sharepoint.com/Documentation/_layouts/15/guestaccess.aspx?guestaccesstoken=7QmdpYpvkm2WCeo9H73rxsEYSIoXKU5J7QicgzqglHs%3d&docid=0195b5722adda4c3badd8d3720f60741f]]|
|数据归档|调用数据归档功能|
|HANA: 使用 HANA 迁移工具进行数据转换|MSSQL - HANA - 转换准备(仅 MSSQL 版本)<br>若要将 MSSQL 数据库转换为 HANA 数据库, 需要执行准备操作.<br>请在迁移前执行此操作. 此功能将删除一些索引和约束.<br>参见: [[必要的步骤|]]<br>*重要*:<br> 若错误启动此功能, 可运行 "数据库测试". 则会重新创建缺失的对象.|

---

返回 [[主页|Home]]
