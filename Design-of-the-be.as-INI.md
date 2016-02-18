## beas INI 的设计
---

- [[beas 访问参数|beas Access parameters]]
- [[beas INI 的设计|Design of the be.as INI]]

---

The beas.INI setup file normally needs no attention since beas performs its setup automatically.
 
But there are other special set-up options
Note that with each update the beas.INI is copied from the server to the client.
 
Only the parameters NOT entered automatically are described here:
 
[CONNECT]
SOFORTANMELDUNG=<user>=<passwort>
                 If this parameter is active, an automatic login takes place
                 via the specified user with the corresponding password
                 as long as no password is entered.
SUPPORTACCESS=N
                 beas features support access.
                 It can be locked through this parameter.

---
返回 [[主页|Home]]