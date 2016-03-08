## MPS

---

Navigation: MRP > MRP Wizard > Planning scenarios:
MPS
No contents entries on this page 
Contents
beas supports special forecasts, which are treated differently than usual forecasts. These can be used to integrate MPS features.
 
MPS
MPS scheduling can be realized in Excel or other programs and then imported by DTW into SAP Business One. As an alternative, you can use the forecast management of  SAP Business One. Enter MPS-forecasts into the MRP-scenario under "MPS".
 
For the requirement computation of MPS-planned items, planned receipts from customer orders, forecasts and SCM orders are ignored and instead planned outflow from the MPS scheduling is used.
MPS takes only place, if the respective item was marked as "MPS"-item. This is done in item master (beas) - Master data - Scheduling - Switch "MPS"
Resulting entries are marked with "MPS"
 
Special forecasts
Special forecast are entered in MRP-scenario under "MPS".
In contrast to MPS-scheduling the respective items are not marked as MPS-items. All planned issues are ignored and not consumed. Peggings arising, are marked with the term "special forecast"
 
 
Note
Planned inflow and outflow of work orders and purchase orders are not affected.
 
 
back to planning scenarios
 