### 服务器管理

---

- [[协议|Administration > Utility programs > Server management introduction > Server management > Protocol]]
- [[计划活动页签|Administration > Utility programs > Server management introduction > Server management > Planned activities tab]]

---

Configuration of Server management
 
Server management Introduction      
  Server Management Administration tab
                     Protocol
      Planned activities tab
              Examples of activities
             E-Mail tab
             Extended tab
Distributed server landscapes
Troubleshooting
 
 
Administration tab
On Administration tab the most important settings are presented for the different servers
 
Other tabs:
Planned activities
E-Mail
General
 
Liste of servers (left)
Field
Description
Status
Status of service(started, stopped, etc.)
Name
Displayed name of service
Type
Type of service (IIS, Tomcat, Apache)
Last checked
Time of last check
Start, Stop, Restart and Control-Center
clip0004
 
Buttons to control the service, call up configuration of  Tomcat or XAMPP
 
Protocol area (left below)
Status of started services
 
clip0005
 
Configurations area (right)
Change settings of the selected service from the list
Field
Description
Server
Displayed name of server
Services
beas-Common Interface
hmtoggle_plus1	Query of beas_common_input table
Planned activities
Execution of planned activities. The next field indicated the interval of query
HTML-Server
Activate the Web-Server-service
Type
hmtoggle_plus1	Determines the type of HTML Server
 
Web Server
Name of the PHP Connector file
beas requires a connector. This is a PHP (Apache) or a JSP (Tomcat-Server)-file. The name is assigned automatically and should not be changed.
Internal Connector
Using an internal connector beas works based on the files. Only the folder to be monitored, needs to be specified here.
Directory connector
Directory, where the connector is stored. The connector consist of a bundle of files, as index.php, or *.jsp and some sub-directories for bitmaps. If XAMPP is used, the path is
c:\xampp\ htdocs\
Directory communication
beas communicates via files with the connector. The directory is allocated automatically and should not be changed. Generally, it is the folder \beasweb\ within the connector folder
External Connector
hmtoggle_plus1	Activate external connector
URL Connector
URL des Connectors
Connector Passwort
Password. Set up on opposite party in common.php
Client-Web-Address
hmtoggle_plus1	URL to reach the server.
Datenbank
All settings for logon to SQL data base
User, password, secured connection

Protocol directory
Folder, where the protocol is stored.  Select a directory, to which both the service as well as the application have access. It is best to choose a directory, which was not created by Windows.
Project directory
Directory for customizations. Normally, the project directory is located at %allusers%. In service mode, this directory is located under Windows\ with resulting access issues. For this reason, the directory must be specified here. Beas generally adds the files to the correct directory.
Performance monitoring
Activate monitoring performance of the HTML-Server (See also: Protocol)
Service pool
By assignment to a service pool you can manage various services in one "pool". If one service has to process more sessions than another, at the moment of first access, the task is re-routed to another service of the pool.
 
Note: for the re-routing to be working correctly, the field Url needs to be always up-to-date.
 
(See also Distributed Server landscape)
 
Buttons
Feld
Description
Current data base
Name and patch of current data base are read out and entered.
Development
Open WEB Apps development window for Import/Export and Editing the Apps
New
Create a new server entry
Delete
Delete the selected server entry
Start server local
Start the selected server in local mode. This mode is used for debugging and development
Protocol
Open the protocol
Event log
Open the Windows-event log
 
 
 
hmtoggle_plus1 Installation notes
 
hmtoggle_plus1	Problems with services


---

返回 [[主页|Home]]