## 成本要素显示

---

Cost elements are analyzed in the precalculation or costing analysis in the area of surcharges, i.e. under the BOMs and work sequences.
 
This area is the calculation template which is defined in Calculation / Calculation Template .
 
The default calculation template "Dft" is supplied with beas.
This represents the material costs, external production costs, and production costs including surcharges. A division into cost elements is not considered here as these must be created separately.
 
To perform an analysis by cost elements, proceed as follows.
 
 
•	Creation of cost element groups and cost elements
•	Storage of cost elements in resources
•	Storage of cost elements in the operation catalog or routings (or these are transferred automatically when new resource entries are created)
•	Copy and edit "DFT" calculation template
•	Remove production costs object
•	Insert new object: Type "Surcharge", surcharge on "Manufacturing costs", reference "Cost element", select the required cost element in "Cost element". Repeat this for all cost elements to be displayed. Alternatively this is also possible or even advisable with cost element groups. Important: The "Manufacturing costs" object must be removed first, otherwise the costs will be calculated in duplicate.
 
 
see
Calculation schema
Calculation objects

---

返回 [[主页|Home]]