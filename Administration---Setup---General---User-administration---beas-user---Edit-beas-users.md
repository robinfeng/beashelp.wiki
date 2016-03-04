## 编辑 beas 用户

---

User administration
  beas user
    Edit beas users
 
Editing screen for ONLY-beas-users, without access to SAP B1
 
Field
Meaning
User
User ID
Note:
If the same user ID exists in SAP Business One - user administration, the SAP Business One ID has priority.
Info
Freetext
Valid
Period of validity from - to. Outside validity period you cannot logon.
Employee
Assignment to SAP Business One user. The DI-API-logon uses this user.
Note
This function is available for compatibility reasons only. you need one SAP Business One license per user, if working with SAP Business One - functions.
Pass word
Pass word for beas logon. There are no restrictions or rules.
Administration Rights
Hooklet, to grant administrative rights in beas
Menu File
hmtoggle_plus1	Menu file for user
If the menu type "beas 2009" is used, you can indicate a menu file to be started, allowing for each user a separate menu.
Setup:
1.	Rename and copy the file "menu.ini" to the project folder
2.	Edit the copied file
3.	File an be entered without indicating the path
Branches
Select the branches in which the user works. This can be used for generating templates and own lists.
 
back to User list

---

返回 [[主页|Home]]