## 硬件需求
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

### MSSQL-Data base server:
None-hosted 环境的最小硬件需求, 参考 SAP 相关规格说明

### HANA-Data base server
参考 SAP 相关规格说明. 建议增加 20% 的附加内存
 
### Minimal hardware requirements for hosted environments (终端服务器):
(数据库不在终端服务器上)
参考 SAP 相关规格说明. 每个终端, 建议增加 20% 的附加内存
_*说明:*_
客户端需要访问 %temp% 文件夹. 此文件夹在注销前不可删除
 
### Minimum hardware requirements Client (MSSQL and HANA)
参考 SAP 相关规格说明.
beas 依赖启用的模块, 需要 0.5 GB 至 1 GB 内存. 需额外计算
若使用其它 Addon 需要更多内存
 
### Mobile Solution
使用移动终端设备

|组件|需求|
|---|---|
|操作系统|operating systems: Windows CE 6.0 and Windows Mobile 6.5 and higher, Android, iOS.Supported browsers: Safari, Opera, Chrome, Firefox, Microsoft Internet Explorer from Version 6)|
|屏幕解析度|最小 240x240|
|技术|HTML, Ajax, Javascript|
|Web 服务器|Tomcat (delivered by SAP), Apache by XAMPP|
|建议设备|Motorola MC9200 [下载规格表](https://www.zebra.com/us/en/products/mobile-computers/handheld/mc9200/mc9200-spec-sheet-en.html) <br> For barcode support, drivers need to be installed to transfer barcode to keyboard|

Other components of Hard and Software need to be checked and released by beas.
 
### FDC-设备

|设备|需求|
|---|---|
|Kaba B-NET 9520|Operating system on the device needs to be current and original, it may not be manipulated|
|Kaba B-WEB 9520|[下载规格表](https://beasgroupag.sharepoint.com/_layouts/15/guestaccess.aspx?guestaccesstoken=NjGM5%2bA3oY4o2FOzBhmzBeoJ1j%2bI%2bdxinXK335uZhKo%3d&docid=0f0fd8a836cf44adc8437165f39705f11)|
|Kaba B-Eco|Not available in DE / AT / CH. [下载规格表](https://beasgroupag.sharepoint.com/_layouts/15/guestaccess.aspx?guestaccesstoken=LQjkEomHtDEUOWcO9hjwAzlhKxUoizoSTST%2b5qGAFNo%3d&docid=01782ba6ed3c04aa0a1826fa782c6c7a1)|

See: [[beas 安装|beas installation]]

---
返回 [[上层|Installation Instructions]]