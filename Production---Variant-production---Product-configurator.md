## 产品配置器

---

- [[配置|Production > Variant production > Product configurator > Configurations]]
- [[配置器|Production > Variant production > Product configurator > Configurator]]
- [[通过配置器创建新物料|Production > Variant production > Product configurator > Creation of new item via configurator]]
- [[配置结构|Production > Variant production > Product configurator > Configuration structure]]
- [[物料清单和工序|Production > Variant production > Product configurator > Bills of materials and operations]]
- [[交叉参考|Production > Variant production > Product configurator > Cross-references]]
- [[语法|Production > Variant production > Product configurator > Syntax]]

---

Navigation: Production > Variant production:
Product configurator
No contents entries on this page 
Contents
Use the Product configurator to configure products in different stages of the business processes. The configurator allows you to generate item, routing, and bill of materials variants easily. Unlike variants, you have the option of forming an infinite number of configurations.
 
You can enter important parameters that characterize a product when creating a customer order or customer quote, so that variants of the products can be defined in Sales already. The product configurator provides a convenient visual interface for this purpose.
Taking the example of configuration for a sofa: If a customer order for such a sofa is created, you can open the configurator from within the order. Now, you can make product-specific adjustments, such as the size or cover fabric of the sofa. This defined characteristic of the “sofa” item is called a variant.
 
You can then generate multilevel work orders directly from a variant, customizing the bill of materials and the routing according to the specifications from the variant - e.g. by including the selected cover fabric in the BOM You can also calculate an existing variant.
 
The system can also access Formulas, Tables, Variables or scripts that were created in the Variant generator . You can use these references to control variant-dependent BOM quantities or add or remove BOM positions.
An example here would be a sofa produced in different lengths.
The quantity of the cover fabric depends on the length of the sofa. The beas product configurator now allows you to calculate the required material based on the length of the sofa. To do this, store a formula for its calculation with the quantity in the bill of materials of the cover fabric. The length - if so defined - can now be used at all levels of the BOM breakdown, so that e.g. the quantity of screws can be calculated depending on the length.
You can also modify operations to determine dependent machines or calculate times.
Another important flag for modifying BOMs is the "Active" flag. You can also store formulas here that can then deactivate or activate entire BOM positions with the result "Y " or "N". For the sofa, for example, the sofa cover to be ordered could be selected depending on the color.
 
linktraining
see Video: Product configurator with scripts
 
linktraining
Training unit 12 Product configurator
 
 
linktraining
Training unit 12a Product configurator:extended examples and data flow
 
 
Automatic transfer of price, Brief description and Description from product configurator into SAP Business One-Form „Sales Order“ or „Quotation“:
For this, you need a specific file, which must exist in the beas project folder. Script-file
 
 
Variant
A variant is a fixed occurrence of the parameters defined in the item.
You can use the customer order (or quote) in SAP Business One to access existing variants for an item In addition, you can change or copy existing variants of this item and generate new variants.
The variant selected or generated in this way is transferred automatically to the customer order or quote line. You can then generate a work order from the customer order. The BOM and routing from the work order are then customized accordingly.
 
 
Calculation of item variants during the sales process
You can perform a calculation for a line, according to its variant, from a quote or order in SAP Business One The calculation is always performed for the line where the cursor is positioned. Parameters not defined in the variant are queried explicitly during the BOM breakdown. A calculation structure modified according to the parameters is created. The result is usually displayed to beas in the calculation window. You can also convert it into a work order.
 
 
Production of customer order-based variants
Use the beas function "Customer order for work order" function to generate a work order for a customer order line. This transaction considers the corresponding variant. In other words, the parameters are evalued during the breakdown according to their occurrences. An order structure matching the variant is created. Parameters not predefined are queried during the BOM breakdown.
 
 