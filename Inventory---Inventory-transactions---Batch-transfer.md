## 批次转移

---

Navigation: Inventory > Inventory transactions:
Batch transfer
No contents entries on this page 
Contents
This module offers the following possibilities:
 
•	Transfer batches or a part of a batch to an existing or a new batch
•	Mix several batches into one
•	Combine several batches of different items with another item or batch
 
Call up via Material management - Batches - Batch transfer
 
 
linktraining
Training unit batch transfer
 
 
Items with different batches and different quantities can be summarized to new batches. The total quantity is proposed by the program and can be changed later. The active batch, marked for editing, is highlighted.
A table with two columns is displayed, the batch is transferred from left to right.
 
                                 from                                                        to
Field
Meaning
Meaning
Batch
Number of original batch
Number of new batch
Quantity
before transfer
after transfer
Status
"released" is required
"released" is required
Batch attribute
free text
free text
Date of permission
Date of permission
for new batch; the current date
Details
free text
free text
 
In addition, a booking reason and reference to this process can be entered. Batch control: original and target batch may not be equal. A pure bin to bin transfer is not possible if there is an assignment to a sales order or if the batch is reserved. After editing by pressing "post batches" the batch is transferred. The button "History" shows all previously performed transfers, for each batch a separate document is created.

Document view
 
Click on a document number, the document view of the batch transfer is displayed. In the header: "batch transfer from" the original batch is displayed, below "batch transfer to" the new, transferred batch with all information.
beas creates a issue document for material and a post in document. Both postings are linked to this process.
 
Field
Meaning
post in document
Material-post in document for this posting
issue document
Material-issue document for this posting
 
 
Functions in customer order
 
Sales - customer order  via Ctrl+Tab in the field "quantity" the batch number selection can be called up to reserve batches. Also reserved batches can be transferred, the reservation is adjusted at a transfer.
 
 
 
Settings
 
Settings for batch transfer are made in the configuration wizard
 
 
 
---

返回 [[主页|Home]]