The **Pigeon.Voice.SDK.dll** contains all the classes required for you to interact with the Pigeon Voice Server. Although many new features are in development the, current features available through the SDK are:

* Develop Pigeon Voice Agents
* Consume the Pigeon Voice REST API using the **PVWebClient** available in the SDK.

The classes available in the SDK are fall under the following categories:

* **Sockets:** all the classes relevant to the handling of LUT and ODR message requests over TCP/IP between the voice devices and the Pigeon Voice Server.

  [[/images/sdk/Pigeon Server SDK Class Diagram - Sockets.png]]

* **Web:** all the classes relevant to the handling of Web requests over HTTP between the voices devices and the Pigeon Voice Server. Additional web utility classes are provided for easy consumption of the Pigeon Voice Server's REST API e.g. PVWebClient.

  [[/images/sdk/Pigeon Server SDK Class Diagram - Web.png]]

* **Utilities**: miscellaneous classes providing to speed up agent development e.g. providing data access to the Pigeon Voice Server's database, sending emails etc.

  [[/images/sdk/Pigeon Server SDK Class Diagram - Utilities.png]]