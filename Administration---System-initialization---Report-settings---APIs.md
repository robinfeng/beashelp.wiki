### API

---

- [[B1 单据生成|Administration > System initialization > Report settings > APIs > b1documentgenerate]]
- [[物料结构|Administration > System initialization > Report settings > APIs > itemstructure]]
- [[生产预留列表|Administration > System initialization > Report settings > APIs > ProdReservationList]]

---

In Macros you can select API's is some windows, which simplifies the creation of Crystal-Reports.
The following APIs are available:
 
Name
Table
Description
B1DocumentGenerate
beas_document_header and line
Prepares a marketing document and inserts it into these tables.
itemstructure
beas_reportanalysis
Creates the structure for an item, including correct quantity calculation.
ProdReservationList
beas_reportanalysis
Calculates the complete material requirement for work orders.
 
The APIs can only be called in specific areas. For example, B1DocumentGenerate can only be called in the marketing area, ProdReservationList only in the production area.

---

返回 [[主页|Home]]