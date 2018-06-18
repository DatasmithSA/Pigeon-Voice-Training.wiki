The following settings can be configured for the Pigeon Voice Server using the Pigeon Voice Manager:

* **Application:** generic settings related to the Pigeon Voice Server.
  - **Application Name:** The name of the application which will be displayed on the root URI.
* **Logging:**: settings related to logging to a text file, the console, Windows Event Viewer or in the PigeonVoice database.
  - **Log To File:** Whether or not to log to a text log file in the executing directory.
  - **Log To Windows Event Log:** Whether or not to log to the Windows Event Log.
  - **Log To Console:** Whether or not to log to the console, which can be seen when running the server as a console application.
  - **Log File Name:** The name of the text log file to log to. The log file is written in the executing directory.
  - **Event Source Name:** The name of the event source to use when logging to the Windows Event Log.
  - **Event Log Name:** he name of the Windows Event Log to log to.
  - **Logging Level:** The extent of messages being logged: None = logging is disabled, Minimum = logs server start/stop and exceptions, Normal = logs additional information messages, Maximum = logs all requests and responses to the server.
  - **Log To Database:** Whether or not to log errors, requests and responses to the server database.
* **Database:** settings related to the PigeonVoice database hosted on Microsoft SQL Server.
  - **Database Connection String:** The connection string to the SQL server database.
  - **Database Command Timeout:** The timeout in milliseconds of command to the database.
  - **LINQ to SQL Classes Assembly File Name:** Assembly containing the LINQ to SQL ORM classes.
  - **LINQ to SQL Classes Namespace:** Namespace of the LINQ to SQL ORM classes inside the assembly.
* **REST Service**: settings related to the REST web service API if using HTTP requests from voice devices.
  - **Rest Service Host Address Suffix:** The suffix to append to the URI on which this Web Service will be accessed i.e. http://localhost:{port_number}/{suffix} e.g. http://localhost:8889/MyService.
  - **Rest Service Port Number:** The port number on which this Web Service should listen for requests from clients i.e. http://localhost:{port_number}/{suffix} e.g. http://localhost:2983/MyService.
  - **Rest Service Use Authentication:** Whether or not the service should authenticate clients attempting to consume the service.
  - **Rest Service Include Exception Detail In Response:** Whether or not to include the exception details including the stack trace in the web response when an unhandled exception occurs.
  - **Rest Service Text Response Encoding:** Encoding to used on the text response from the service.
  - **Rest Service Max Buffer Pool Size:** The maximum amount of memory allocated, in bytes, for the buffer manager that manages the buffers required by endpoints that use this binding.
  - **Rest Service Max Buffer Size:** The maximum amount of memory allocated, in bytes, for use by the manager of the message buffers that receive messages from the channel.
  - **Rest Service Max Received Message Size:** The maximum size, in bytes, for a message that can be processed by the binding.
  - **Rest Service Trace Http Messages:** Whether to trace and log HTTP messages.
  - **Rest Service Trace Http Message Headers:** Whether to trace and log HTTP headers.
  - **Rest Service Audit Service Calls:** Whether to audit (log) calls on this web service.
  - **Rest Handle Exceptions On Client Connection Accepted:** Whether or not the server will handle exceptions (logging and email notifications) after HTTP client connections have been accepted. If set to true, exception handling is optional in your custom agents.
  - **Rest Return Response On Agent Exceptions:** Whether or not to return a result to the client when exceptions are thrown by web agents.
  - **Rest Client Date Time Format:** The date time format used in the messages being sent by the client in web requests.
  - **Include Type Names In Json Response:** Whether or not to include the type names in the JSON serialized responses from the web service.
* **Socket Server:** settings related to the socket server handling LUT and ODR requests from voice devices.
  - **Socket Server Listen On Any Network Interface:** Indicates that the socket server must listen on any network interface i.e. not limited to a single IP address on one interface.
  - **Socket Server Hosting IP Address:** The IP address at which to host the socket server.
  - **Socket Server Lut Port Number:** The port number on which to list and respond to LUT requests.
  - **Socket Server Odr Port Number:** The port number on which to list and respond to ODR requests.
  - **SocketServerEndOfRecordTerminator:** Character sequence appended to the end of each LUT/ODR record to indicate the end of the record.
  - **Socket Server End Of Record Set Terminator:** Character sequence appended to the end of the each LUT/ODR record set (table) to indicate the end of the record set.
  - **Socket Server Send Odr Confirmation Byte:** Whether or not to respond with a confirmation to an ODR message from a client.
  - **Socket Server Odr Confirmation Byte Character:** The confirmation character (byte) to respond with to an ODR from a client.
  - **Socket Server Handle Exceptions On Client Connection Accepted:** Whether or not the server will handle exceptions (logging and email notifications) after TCP/IP client connections have been accepted. If set to true, exception handling is optional in your custom agents.
  - **Socket Server Return Response OnLut Agent Exceptions:** Whether or not to return a result to the client when exceptions are thrown by LUT socket agents.
  - **SocketClientDateTimeFormat:** The date time format used in the messages being sent by the client in LUT and ODR messages.
* 