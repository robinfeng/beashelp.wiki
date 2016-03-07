## 委外生产
---

- [[委外生产|Production > External production > External production]]

---

Navigation: Production:
External Production
No contents entries on this page 
Contents
External production is an external service, which creates external costs (Purchase Order, Incoming Invoice) and lead times. Administration of external operations is performed exclusively in work order structure view or the external operation system, divided in collective orders, provisions, goods receipt and posting of provision parts.
 
 
 
linktraining
Example video External operation with provision
 
 
External manufacturing: process description
 
Prerequisites and important settings
 
hmtoggle_plus1	Customized adaptation
 
hmtoggle_plus1	Data structure
 
Data structure in external operation
 
Workorder Table
  BEAS_FTAPL Routing external operation (Resource BEAS_APLATZ.AUSWAERTSBEARBEITUNG = J)
    OPOR/POR1 Purchase SAP Business One (U_BELNRID,U_BELPOSID, U_POSID)
       BEAS_OWING_SUPPLIES Provision (U_BELNRID,U_BELPOSID, U_POSID)
          OWTR, WTR1 Transfer (u_beas_fpq)
             OPDN/PDN1 Purchase Order Goods receipt (-1 * u_BEAS_FPQ = )
                BEAS_OWING_DELIVERY (Provision parts Goods receipt) (-1 * PDN.U_BEAS_FPQ = DocEntry)
 
 
 
 

---
返回 [[上层|Production]]