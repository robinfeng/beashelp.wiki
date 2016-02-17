## 打印和报表设置
---

- [[语言|Administration > System initialization > Configuration wizard > Administration > Language]]
- [[视图|Administration > System initialization > Configuration wizard > Administration > View]]
- [[打印和报表设置|Administration > System initialization > Configuration wizard > Administration > Print and report settings]]
- [[其它设置|Administration > System initialization > Configuration wizard > Administration > Further setup]]
- [[激活模块|Administration > System initialization > Configuration wizard > Administration > Modules to be activated]]

---

Print and Report Setup
Name
Description
Microsoft Word folder for templates
Specifies the path where  Word documents are filed. If emails and faxes are created using the  SAP Business One messaging system, this must be a released directory accessible by all.
Microsoft excel folder for templates
Specifies the path where Excel documents are filed. If emails and faxes are created using the  SAP Business One messaging system, this must be a released directory accessible by all.
Folder for pictures
enter path to pictures folder
Folder for attachments
enter path to attachments folder
Header
free text field: enter a header
Report template
The window for editing reports opens when you click on the "Edit" button.
 
 
Printing Crystal Reports
beas supports printing documents with Crystal. Further information see Crystal
 
Name
Description
Print B1 documents with Crystal
Document can be viewed in a separate beas program task which sometimes increases run time stability.
Documents are printed via <%PFAD BENUTZERVERWALTUNG%> - function using Crystal. Advantage: very simple creation of complex, multi-language reports using the available API.
See Report settings, Macros, Crystal, b1documentgenerate
do not delete beas_document_xxx
If you enable this option, entries in beas_document_header/line are deleted after 3 days.
Important: in this case, in the Crystal-document BEAS_DOCUMENT_HEADER.ID needs to be indicated as parameter.
See Crystal, b1documentgenerate
Use Internal Crystal Report viewer
Documents that are generated in Crystal Reports open in a separate viewer. However if the document is output within the SAP interface, instability is likely.
If the option is deactivated, for a preview a PDF document is created and displayed using the PDF viewer installed on the PC. This option is recommended.
 
 
 
 
E-mail
Name
Description
Standard email sending
Indicates the technology used to send emails.
See
Email-Client-Types
User EMail Setup
Printing and report settings
Default E-mail account
opens settings for e-mail account: address, SMTP-port, SSL, password etc.

---
返回 [[主页|Home]]