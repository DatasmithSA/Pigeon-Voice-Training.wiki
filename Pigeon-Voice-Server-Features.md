The **Pigeon Voice Server** provides the following features:

* **Protocols:** 
  - **TCP/IP:** handling all the underlying TCP/IP communication between the voice device and server. Developers therefore do need to worry about working with sockets and the Vocollect proprietary LUT and ODR message formats.
  - **HTTP:** handling all underlying HTTP communication between the voice device and server. Developers therefore do need to worry about working with or developing their own REST API.
* **Vocollect Compatibility:** 
  - **Task Builder Tasks:** compatible with Tasks developed with Vocollect Task Builder running on Voice Client.
  - **Voice Artisan Voice Applications:** compatible with Voice Applications developed with Vocollect Voice Artisan.
  - **Voice Direct:** compatible with Vocollect's Voice Direct Task and Voice Application, thus allowing server 
* **Logging:** Logs all requests to its SQL Server Database, Windows Event Log, Log File and Console.
* **Email Notifications:** on exceptions for both the server itself as well as requests from voice devices.
side integrators to handle requests from Voice Direct.
* **Exception Handling:** server can be configured to automatically handle exceptions (logging, emails etc.) or it can be disabled allowing custom agents to handle the exceptions.
* **Dual Running Mode:** the server can be run as a:
  - **Windows Service:** without requiring a Microsoft IIS web server to be installed and configured on the Windows server.
  - **Console Application:** for testing and debugging in order to view requests and responses in real-time.
* **Debugging:** allowing developers to attached to the server process and debug their customer agents (plugins).
* **Authentication:** 
  - Windows Authentication
  - Forms Authentication
* **Configuration Manager:**
  - Configure all server settings
  - View Connected Devices
  - Licensing
  - Log Viewer:
    - Exceptions
    - Device Requests
    - Server Responses
    - Server Activity
* **SDK**: the Pigeon Voice SDK allows for easy interaction with the Pigeon Voice Server, such as to handle message requests from voice devices by developing custom agents, or firing off emails alerts, or logging to the Pigeon database etc.