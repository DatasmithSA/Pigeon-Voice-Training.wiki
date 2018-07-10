After [creating a Pigeon Voice Agents library](Pigeon-Agents-Development-Agents-Library), follow the initial steps in creating a LUT agent, by adding a class, inheriting from the PVLutAgentBase class and overriding the base class' Process method.

Add the following code to create the Pick Items agent:

```C#

    #region Using Directives

    using System;
    using System.Collections.Generic;
    using Pigeon.Voice.SDK.AgentBase.TCP_IP;
    using Pigeon.Voice.SDK.Sockets.LUT;
    using Pigeon.Voice.Demo.Agents.Data.ORM;
    using Pigeon.Voice.SDK.Sockets;
    using Pigeon.Voice.Demo.Agents.Data.DB;

    #endregion //Using Directives

    public class LutPickItemsAgent : PVLutAgentBase
    {
        #region Methods

        public override void Process(PVLutResponse response)
        {
            try
            {
                GetInputParameters(response.Request, out int pickListNumber);
                List<PickItem> result = AgentsDBContext.Create().GetPickListItems(pickListNumber);
                result.ForEach(p => response.AddRecord(new List<string>()
                {
                    0.ToString(),
                    string.Empty,
                    p.Sku,
                    p.Location,
                    p.CheckDigits,
                    p.QuantityToPick.ToString(),
                    p.QuantityToPick.ToString(), //Quantity remaining. Field used only on the device.
                    p.Description,
                    p.QuantityPicked.HasValue ? p.QuantityPicked.Value.ToString() : 0.ToString(), //Field used only on the device.
                    p.PickStatusCode.HasValue ? p.PickStatusCode.ToString() : string.Empty //Field used only on the device.
                }));
            }
            catch (Exception ex)
            {
                response.Records.Clear();
                response.AddRecord(new List<string>() { 1.ToString(), ex.Message });
                throw ex;
            }
        }

        private void GetInputParameters(PVSocketRequest request, out int pickListNumber)
        {
            if (request.InputRecordFieldValues.Count != 1)
            {
                throw new Exception(string.Format("Invalid number of inputs supplied to {0}.", request.CommandName));
            }
            if (!int.TryParse(request[0], out pickListNumber))
            {
                throw new Exception(string.Format("Pick list number {0} cannot be converted to an integer.", request[0]));
            }
        }

        #endregion //Methods
    }

```

1. **Get input parameters:** The LutPickListAgent does not have any input parameters since the only parameter required from the device is the Operator ID. The OperatorId property is provided in every request to an agent, hence the Voice Application does not explicitly send it as an input parameter. Instead the operator ID is retrieved from the Request.
2. **Query database:** an AgentsDBContext is created and the GetPickList method is called by passing in the operator ID from the request.
   - If there is an error, such as not pick lists being available the GetPickList method will throw an exception, the Process method will catch it and add an output record with a result code of 1 and the result message being the exception's message. The device will interpret any result code other than 0 as an error and speak the result message to the operator.
   - If the GetPickList method executes successfully, it will return a PickList object containing all the database fields mapped to the PickList table in the database:
     - **Result Code** of 0 and an empty **Result Message**. This will indicate to the device a successful attempt at getting a pick list header.
     - **Pick List Number** is returned as part of the record too. The Voice Application on the device will use this pick list number on the next request to the **LutPickItemsAgent** to download the items for this pick list.
     - **Picked** bit is returned to the device i.e. the boolean Picked field is converted to an integer (0 or 1) before adding it to the output record to the device.