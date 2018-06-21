Settings related to the socket server handling LUT and ODR requests from voice devices.
* **Socket Server Listen On Any Network Interface:** Indicates that the socket server must listen on any network interface i.e. not limited to a single IP address on one interface.
* **Socket Server Hosting IP Address:** The IP address at which to host the socket server.
* **Socket Server Lut Port Number:** The port number on which to list and respond to LUT requests.
* **Socket Server Odr Port Number:** The port number on which to list and respond to ODR requests.
* **SocketServerEndOfRecordTerminator:** Character sequence appended to the end of each LUT/ODR record to indicate the end of the record.
* **Socket Server End Of Record Set Terminator:** Character sequence appended to the end of the each LUT/ODR record set (table) to indicate the end of the record set.
* **Socket Server Send Odr Confirmation Byte:** Whether or not to respond with a confirmation to an ODR message from a client.
* **Socket Server Odr Confirmation Byte Character:** The confirmation character (byte) to respond with to an ODR from a client.
* **Socket Server Handle Exceptions On Client Connection Accepted:** Whether or not the server will handle exceptions (logging and email notifications) after TCP/IP client connections have been accepted. If set to true, exception handling is optional in your custom agents.
* **Socket Server Return Response On Lut Agent Exceptions:** Whether or not to return a result to the client when exceptions are thrown by LUT socket agents.
* **Socket Client Date Time Format:** The date time format used in the messages being sent by the client in LUT and ODR messages.