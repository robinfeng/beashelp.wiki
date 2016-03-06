## 生产工单结构

---

- [[生产工单结构工单|Production > Work order general > WO structure > WO structure work order]]
- [[生产工单结构装配件|Production > Work order general > WO structure > WO structure assembly]]
- [[生产工单结构BOM|Production > Work order general > WO structure > WO structure BOM]]
- [[生产工单结构工序|Production > Work order general > WO structure > WO structure operation]]
- [[生产工单结构质检工单|Production > Work order general > WO structure > WO structure QC orders]]
- [[生产工单结构物料过账|Production > Work order general > WO structure > WO structure material postings]]
- [[生产工单结构工时反馈|Production > Work order general > WO structure > WO structure time receipts]]
- [[生产工单结构后期计算|Production > Work order general > WO structure > WO post-calculation]]
- [[生产工单结构视图窗口设置|Production > Work order general > WO structure > Window setting WO structure view]]
- [[物料需求报告|Production > Work order general > WO structure > Material requirement report]]
- [[链接序列号/批次|Production > Work order general > WO structure > Link serial numbers/batches]]
- [[链接(工单物料-单据)|Production > Work order general > WO structure > Link (WO item - Document)]]
- [[发料/预留界面|Production > Work order general > WO structure > Issue/Reservations screen]]
- [[批量收货|Production > Work order general > WO structure > Collective receipt]]

---

Navigation: Production > Work order general:
Work order
No contents entries on this page 
Contents
The Work Orders window is the central window for managing all production functions.
 
Work orders
 WO structure view
         Work order document
 Work orders list
 Assemblies
 WO-lists
 
The work orders are shown as structure.
 
 
project_yellow
Work order








tool-baugruppe
Assembly
















item_bom
BOM item









Material






resource1
Reservations







Batch information












operation
Routing
















timereceipt_gray
Time receipts






qc_header
QC-orders








 
 
In this list routings, BOMs, Assemblies, Time receipts can be administrated, created new and deleted.
Double click the upper level (black font) or marked it with an orange bar and press the Edit button to open the work order document        
 
 
If the work order is not expanded, on the right in column "actual" icons are displayed, indicating the current status of the work order.
Right to it, (column drawing number) the utilization of the affected resource is displayed for a selected period in an graphical view.
 
hmtoggle_plus1	Notes
 
Slow buildup
Much information is displayed. For large data bases this could take much time. There are possibilities to optimize the buildup of the structure view
1. Reduce number of rows to be displayed (Template or general setting in Configuration wizard - System)
2. Disable the Extended status display
 
Slow expansion
The "complete expansions" of a structure can takes much time, it is a complex process. If you have large structures, you could use instead "structure search". Or use the simple structure display in Work orders - Assemblies
 
Export to Excel
It is not possible to export the complete information of a structure views.
 
Adaptation
Structure views are adjustable only to a limited extent. Templates are supported, but only on work order level and only in areas of design, filter and sorting. Additional information see Window settings
 
 
 
Meaning of the icons
Work order
Icon
Description
project_blueproject_yellow
Work order (different icons for different types, default:orange)
Abort
hmtoggle_plus1	Errors in the work order

Work order status: scheduled in APS
fa gedruckt
Work order status: printed
fa angemeldet
Work order status: logged on
flagred
blocked
flagyellow
not scheduled
flaggreen
released and scheduled
 
 
There are many context depending functions (right click menu) depending on the line - the type of entry - specific features are available.
Right click above in the window (below the title line) opens the window settings for the structure view. See Configuration of WO structure view
 
 
Lower buttons
Button
Description
Call up
 
Open the screen "Customer order to work order" to create work orders from sales orders
Post-calculation
Creates a temporary post-calculation for the current work order
 
Notes for structural view see Item structure view - Notes
 
back to work order general
 
 
See
Item structure view
Configuration of WO structure view
Item breakdown
Data record selection
Window
 
---

返回 [[主页|Home]]