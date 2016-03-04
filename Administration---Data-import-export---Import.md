## 导入

---

- [[定义数据目的|Administration > Data import export > Import > Definition data target]]
- [[创建链接|Administration > Data import export > Import > Create connection]]
- [[定义来源表|Administration > Data import export > Import > Definition source table]]
- [[字段定义|Administration > Data import export > Import > Field definitions]]
- [[扩展字段定义|Administration > Data import export > Import > Expended field definitions]]
- [[详细信息|Administration > Data import export > Import > Detail information]]
- [[导入默认 Excel|Administration > Data import export > Import > Importing excel defaults]]
- [[开始导入|Administration > Data import export > Import > Start import process]]
- [[导入默认设置|Administration > Data import export > Import > Forwarding of the import defaults]]

---

Navigation: Administration > Data import/export:
Import
No contents entries on this page 
Contents
The SAP DTW must always be used for importing SAP master data. The beas Import function may be used only for beas data.
 
 
beas needs a definition of the data target and the data source. The data target may be a permanently defined specification or it may be defined as desired.
The data source consists of a query (select instruction) to a SQL-capable data source, connected through ODBC, or of any text file. In turn, the individual fields can be mapped freely and directly between target and source, or they can be mapped through formulas, formats, etc. A data target can either be newly entered or synchronized or only synchronized.
 
 
The import program should only be used if the user is very familiar with the table structure of beas and SAP Business One. The database can be destroyed if handled incorrectly, to the point where it becomes unusable.
 
Import process
 
1.	Define the data target and assign a unique number to the data target
2.	Enter a designation
3.	Determine the import type, usually insert+update
4.	Maximum number of records to be read. Empty=All
5.	Determine ODBC/DSN data source, enter through DETAIL, if applicable
6.	Determine data source (e.g. source database)
7.	Use FIELDS to map the source fields to the target fields
8.	Import the source database with IMPORT
 
 
 
Right click menu
Name
Description
New
Create new entry
Copy
Copy selected entry
Delete
Delete selected entry
Detail
Open detail information
Fields
Open field definition for import
Import
Start the import process
Setup import and export
Import and export settings to files
 
Target folder is the Temp-folder of the current Windows-user. After Export it is opened immediately.
 
linktraining
 
Training unit Data import
 

---

返回 [[主页|Home]]
