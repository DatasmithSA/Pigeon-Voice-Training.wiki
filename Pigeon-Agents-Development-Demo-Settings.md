We will need to provide some settings in order to configure the demo Pigeon Voice Agents. Using the Figlut Server Toolkit, we will create a settings class that will be serialised and deserialised to an XML settings file.

1. Add a new class in the agents library project and call it **AgentsSettings**.
2. Add a reference to the Figlut.Server.Toolkit.dll to your agents library project.
3. Add a using clause to the top of the new the AgentsSettings class file: **using Figlut.Server.Toolkit.Utilities.SettingsFile;**
4. Inherit from the Figlut "Settings" class.
5. We will only need two settings to supply the connection string to the demo SQL Server database and command timeout. Here is the complete code of this class:


   `


    public class AgentsSettings : Settings
    {

    }

   `
