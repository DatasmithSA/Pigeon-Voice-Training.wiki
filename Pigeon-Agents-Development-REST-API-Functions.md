Pigeon Voice Server provides a REST API for interacting with the server from a third party application. The **PVWebClient** is a web client utility class provided in the Pigeon Voice SDK allowing easy consumption of the REST API from a .NET application.

* **Constructing a PVWebClient**: the web client can be constructed by passing i the following parameters on the constructor:

  - **URL** of the Pigeon Voice REST API.
  - **Username and password** of an authorised Windows user. The username and password is only necessary if the **REST Service User Authentication** setting is enabled on the server, which will enable Windows Authentication on the REST API. If this setting is disabled, the username and password may be omitted i.e. nulls can be passed in.
  - **Timeout:** the web request timeout when calling the Pigeon Voice REST API with the the PVWebClient.

'


        private static PVWebClient CreatePigeonVoiceVWebClient()
        {
            return new PVWebClient(
                "http://127.0.0.1:80/PigeonVoice", 
                Environment.UserName, 
                "password", 30000);
        }


'

Although more features are in the development pipeline, the following functions are currently available through the REST API and and PVWebClient:

* **ConnectionTest**: performing a connection test to ensure the Pigeon Voice Server is online and accessible. The function returns back the logged in user.

'

        private static void ConnectionTest()
        {
            string userName = (new PVWebClient(
                "http://127.0.0.1:80/PigeonVoice", 
                Environment.UserName, "" +
                "password", 30000)).ConnectionTest();

            Console.WriteLine("Logged in user: {0}", userName);
        }

'

* **GetConnectedDevices**: returns a list of **DeviceInfo** objects representing devices that are currently connected to the Pigeon Voice Server. Each device DeviceInfo object provides, the OperatorId that is currently logged in on the device, the device ID (serial number), the last message that was received from the device, the date/time on the device as well as the server date/time of the last message request.

'

       private static void GetConnectedDevices()
        {
            List<DeviceInfo> connectedDevice = (new PVWebClient(
                "http://127.0.0.1:80/PigeonVoice", 
                Environment.UserName, "password", 30000)).GetConnectedDevices();

            Console.WriteLine("Devices Connected to Pigeon Voice Server");
            connectedDevice.ForEach(device =>
            {
                Console.WriteLine(device.DeviceId);
                Console.WriteLine(device.LastOperatorId);
                Console.WriteLine(device.LastRequestMessage);
                Console.WriteLine(device.LastClientDateTimeConnected);
                Console.WriteLine(device.LastServerDateTimeConnected);
            });
        }

'