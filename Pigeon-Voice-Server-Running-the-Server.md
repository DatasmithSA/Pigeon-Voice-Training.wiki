The Pigeon Voice Server can be executed as either a console application for Windows Service. N.B. the server can only run in one of these modes at any given time e.g. before starting server in console mode, the Windows Service needs to be stopped first if it is already running.

* **Windows Service:** under normal operations in a production environment the server must run as a Windows Service. 
  - Open Windows Services by opening the Windows Run dialog and running the command **services.msc**
  - Look for the **Pigeon Voice Service**.
  - Right click the service and click "Start" to start it.
[[/images/Pigeon-Voice-Server-Windows-Service.png]]