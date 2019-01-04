# WebServer Client Mode Switching

The concept flow for the webserver that is implemented in this fork.  
With the modifications to the web server to support mode switching for a the client we can do the following...


![Webserver mode switching - flow](http://www.logicmetaworks.com/robin/GIT/sonoff-tasmota/images/web/webserver-clientModeFlow.jpg)

Notes
* Only works if an Admin password is set, if not then the unit will start the server in the coded Mode
* The permission level is managed at query time by the unit
* "Logout" option at the top-right.  Hit it.. and login as "user"/"admin".
* Cancelling a login prompt will leave you at a null screen
* "User" username and password is currently just user/password in this test implementation- will address this.