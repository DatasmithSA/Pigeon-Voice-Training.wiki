If email notifications are enabled on the Pigeon Voice Server, it will trigger an email alert to the default email recipients whenever an exception occurs on Pigeon Voice Server and/or in a custom agent e.g. a missing parameter sent by a device, connection error to a device or host system (e.g. WMS) etc. Full details of the exception as well as the event details are logged and emailed. The name of the host running the Pigeon Voice Server is also included in the email alert. Below is an example of such an email alert:

_This is a test error._

   _at Pigeon.Voice.SDK.Sockets.LUT.PVLutSocketServer.ExecuteAgent(TcpClient client, NetworkStream networkStream, PVDatabaseContext entityContext, PVSocketRequest request, PVLutResponse response) in C:\Docs\Git\Pigeon-Voice\source\trunk\Pigeon.Voice\Pigeon.Voice.SDK\Sockets\LUT\PVLutSocketServer.cs:line 218_
   _at Pigeon.Voice.SDK.Sockets.LUT.PVLutSocketServer.OnClientConnectionAccepted(TcpClient client) in C:\Docs\Git\Pigeon-Voice\source\trunk\Pigeon.Voice\Pigeon.Voice.SDK\Sockets\LUT\PVLutSocketServer.cs:line 156_

_*** Event Details ***_

_Client IP: 127.0.0.1_

_Thread ID: 6_

_Command Name: DigisticsGetCompanyMessageAgent_

_Request Date (original format) Client : 2019-11-22 14:09:47_

_Request Date Client : 22/11/2019 14:09:47_

_Request Date Server: 22/11/2019 14:09:47_

_Device ID: 12345678_

_Operator ID: luckyboyn_




_Email originated from host: WORKGROUP\PAULKOLOZSV38D1_