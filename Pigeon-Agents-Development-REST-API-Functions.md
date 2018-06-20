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