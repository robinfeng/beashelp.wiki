### 分发

---

Distribution is only necessary, if no central folder for customizations was set up. see setup folder for customizations
All development work is stored locally in the directory c:\program files\beas\beas software\project\[name].
 
Once completed, the contents of this directory are copied manually to the server:
\\[servername]\b1_shr\beas\project\[name]
 
Lastly, via Extra / Add-on Management / Development / Customer-Specification "Force client update" the clients are instructed to perform an update.
 
 
Note:
For the clients, the directory \\[servername]\b1_shr must be specified as the program server directory.
This is done either during the client installation or
a) beas without starting SAP Business One
b) In the login window "Option" under "Program server"
The download is only performed when the application is restarted.
 
see setup folder for customizations
 
 
back to customer specific adaption

---

返回 [[主页|Home]]