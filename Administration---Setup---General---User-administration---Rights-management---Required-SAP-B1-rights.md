## 需要 SAP B1 权限

---

For many functions beas uses the DI-API of SAP Business One. Various authorizations are required to run DI-API-objects. After a time receipt a journal entry is created. Accordingly, the user needs the authorization "create journal entries"
To make sure, that the user can execute all beas functions, there are the following possibilities:
 
From SAP B1 Version 9.1
The user requires the following authorization
 
Administration - System initialization - Authorization - General Authorizations
Select employee or authorizations group
General Authorizations - last entry "Disable DI-API-Authorization" set to "full"
 
 
hmtoggle_plus1	Until  SAP B1 Version 9.0
1.	The user requires always rights for item editing, journal entries, material postings etc. To make it simple, grant the user all rights.
 
2.	The user needs at least a "Limited Logistics User"-license or the "Professional User" - license
 
3.	Register the user in SAP Business One and click in menu bar above on "Form settings" or select "EXTRA" - Form settings and deselect all functions which the user may not access. See Form settings
 
According to SAP this problem will be fixed in Version 9.1. From a certain patch the DI-API will no more consider SAP-authorizations.
 
As of 28.3.2014
 
 
 
See Terminal

---

返回 [[主页|Home]]