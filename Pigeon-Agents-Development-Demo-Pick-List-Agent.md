After [creating a Pigeon Voice Agents library](Pigeon-Agents-Development-Agents-Library), follow the initial steps in creating a LUT agent, by adding a class, inheriting from the PVLutAgentBase class and overriding the base class' Process method.

Add the following code to create the Pick List agent:

```C#

    public class LutPickListAgent : PVLutAgentBase
    {
        #region Methods

        public override void Process(PVLutResponse response)
        {
            try
            {   
                PickList result = AgentsDBContext.Create().GetPickList(response.Request.OperatorId);
                response.AddRecord(new List<string>()
                {
                    0.ToString(),
                    string.Empty,
                    result.PickListNumber.ToString(),
                    Convert.ToInt32(result.Picked).ToString(),
                });
            }
            catch (Exception ex)
            {
                response.Records.Clear();
                response.AddRecord(new List<string>() { 1.ToString(), ex.Message });
                throw ex;
            }
        }

        #endregion //Methods
    }

```

1. **Get input parameters:** The LutLoginAgent simply reads the input parameters, which in this case is only the password. This is done in the GetInputParameters method, by reading the input parameters from the Request i.e. a property of the PVLutResponse parameter on the agent's process method). The OperatorId property is provided in every request to an agent, hence the Voice Application does not explicitly send it as an input parameter. Instead the operator ID is retrieved from the Request.
2. **Query database:** an AgentsDBContext is created and the Login method is called by passing in the operator ID and password. 
   - If the operator ID and/or password is incorrect the AgentsDBContext's Login will throw an exception, in which case the Process method will catch it and add an output record with a result code of 1 and the result message being the exception's message. The device will interpret any result code other than 0 as an error and speak the result message to the operator.
   - If the login method executes successfully, we then add an output record with a result code of 0 and an empty result message. This will indicate to he device a successful login attempt.