[[/images/Pigeon-Logo.png]]

The **Pigeon Voice Training** repository provides source code samples, demo voice applications and documentation to assist Datasmith partners and customers in getting started with Datasmith's **Pigeon Voice Server**.

The Pigeon Voice Server provides an easy and flexible way to integrate Vocollect voice applications into any backend system (e.g. WMS, ERP etc.) without having to deal with the technical complexities and proprietary message formats of messages being sent to and from Vocollect devices. While the Pigeon Voice Server handles the messages to and from the Vocollect devices, an WMS/ERP integrator can simply focus on the integration into the backend WMS/ERP system without requiring extensive knowledge about Vocollect voice solutions. This is achieved by developing plugins on the Pigeon Voice server to handle the device requests by performing queries on the WMS/ERP system and populate the responses to the Vocollect Voice devices.

These Pigeon Voice Server plugins are referred to as agents. The agents are developed by implementing the Pigeon Voice SDK and can be coded in any Microsoft .NET based programming language such as C# or VB.NET.

**Who the Pigeon Voice Server and training is for**:
* **WMS vendors:** that would like to voice enable their WMS and would prefer to handle all the server-side code themselves without requiring Vocollect certified implementation specialists to perform the integration.
* **Vocollect Partners:** that are interested in a middleware server that enables them to easily perform flexible integrations into any WMS/ERP without requiring fairly large R&D efforts i.e. by dealing with the complexities of handling proprietary Vocollect messages to and from devices. The code required to handle a message from the device and supply response can be trimmed down to a few lines of code, which can be written in a few minutes.

Example of a Voice agent responding to a login request from the device:

`




    public class LutLoginAgent : PVLutAgentBase
    {
        #region Methods

        public override void Process(PVLutResponse response)
        {
            try
            {
                GetInputParameters(response.Request, out string password);
                AgentsDBContext.Create().Login(response.Request.OperatorId, password);
                response.AddRecord(new List<string>() { 0.ToString(), string.Empty });
            }
            catch (Exception ex)
            {
                response.Records.Clear();
                response.AddRecord(new List<string>() { 1.ToString(), ex.Message });
                throw ex;
            }
        }

        private void GetInputParameters(PVSocketRequest request, out string password)
        {
            if (request.InputRecordFieldValues.Count != 1)
            {
                throw new Exception(string.Format("Invalid number of inputs supplied to {0}.", request.CommandName));
            }
            password = request[0];
        }

        #endregion //Methods
    }
`

**Table of contents:**

* Introduction:
  - [Voice Solutions Overview](Voice-Solutions-Overview)
  - [Vocollect Voice Technology Overview](Vocollect-Voice-Technology-Overview)
  - [Pigeon Voice Server Overview](Pigeon-Voice-Server-Overview)
* Pigeon Voice Training:
  - [Pigeon Voice Training Prerequisites](Pigeon-Voice-Training-Prerequisites)