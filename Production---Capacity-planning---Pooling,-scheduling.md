## 池, 排程

---

- [[池控制|Production > Capacity planning > Pooling, scheduling > Pool control]]

---

This is a batch function allowing all to define and recalculate all pools.
 
Field
Meaning
Current pool also?
Should the current pool also be calculated? If no, all pools except the first one are re-calculated.
If yes, ensure, that no employee is working operations of the current pool, because the pool list would be re-calculated and it may be that current orders are not displayed anymore.
Only resource
Should the pool only be recalculated for one resource?
 
The calculation can be started with START.
 
An automated calculation can be scheduled, for example at night. Therefore, the event "calculate pool" is available in activity administration.
 
see
Pool Control
Capacity planning
Priorities
 
---

返回 [[主页|Home]]