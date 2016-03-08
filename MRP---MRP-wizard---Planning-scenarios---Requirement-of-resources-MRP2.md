## MRP2 资源需求

---

- [[固定资源|MRP > MRP wizard > Planning scenarios > Requirement of resources MRP2 > Peggings resources]]

---

Navigation: MRP > MRP Wizard > Planning scenarios:
Requirement of resources MRP2
No contents entries on this page 
Contents
Planned resource dispatching for this scenario is displayed as follows:
 
Forecasts
hmtoggle_plus1	Forecasts, Order multiples,  Planned work orders without customer reference, Minimum inventory, Sums
 
Type
Description
Prognose
Forecasts, selected in MRP wizard
Order multiples
If Order multiples are enabled in MRP wizard and in the item an order multiple was defined, the lower assembly structure will not be summed up. The lower structure will have no relation to sales orders, forecasts, minimum inventory and will be displayed under Forecasts.
Planned work orders
Planned work orders without a customer
Sums
If you work with sums (per day, week, month) the reference to peggings is lost (to work order, sales order etc). That why these will be displayed under forecasts.
Minimum inventory
Requirement from minimum stock
Sales order
hmtoggle_plus1	Sales orders, Advance invoices, planned work orders with customer reference
Sales order
Sales order or advance invoices
Planned work orders
Planned work orders without a customer
 
Work orders
Work order (except planned work orders)
 
Display is in %, of the available time according to resource scheduling.
In "resources" you can selected multiple resources at once. In this case, multiple bars will be presented one below the other. Using Ctrl + mouse wheel you can reduce the view, to have multiple bar graphs displayed simultaneously. Printing is also possible.
 
 
Function
Meaning
Date
According to the selected period, scroll back and forward a day, week or month
Resource
Change the resource in the current line
Resources
Select several resources for viewing
Day/Week/Month
Switch to view per ...
Scenario
Select scenario. Only scenarios with enabled resource scheduling are available
Date from
Direct selection of start date
 
List of peggings
Click on a bar opens an other window in which the originators for the resource utilization are displayed. In this screen always all peggings are displayed, (customer order, work order) no matter if the orange, green or blue are was clicked.
Forecast, sums and order multiples are not displayed.
 
Note
Dispatched resources from the past are always set to presence. The first bar contains times from the past, thus it could look like an overload on the first day.
 
 
hmtoggle_plus1	Customizations
 
hmtoggle_plus1	Data structure
 
Data structure in MRP2
 
BEAS_MRP_PLANUNG Header of Material Requirement Planing
  BEAS_MRP_RESOUCE Planing Times
    BEAS_MRP_DETAIL Detail Information, linked with Uid
 
 
 

back to planning scenarios
 
Window: mrp_view_resource
 