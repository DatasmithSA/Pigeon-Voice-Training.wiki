We will need to provide some settings in order to configure the demo Pigeon Voice Agents. Using the Figlut Server Toolkit, we will create a settings class that will be serialised and deserialised to an XML settings file.

1. Add a new class in the agents library project and call it **AgentsSettings**.
2. Add a reference to the Figlut.Server.Toolkit.dll to your agents library project.
3. Add a using clause to the top of the new the AgentsSettings class file: **using Figlut.Server.Toolkit.Utilities.SettingsFile;**
4. Inherit from the Figlut "Settings" class.
5. We will only need two settings to supply the connection string to the demo SQL Server database and command timeout. Here is the complete code of this class:
   `

    #region Using Directives

    using System;
    using System.Collections.Generic;
    using System.Linq;
    using System.Text;
    using System.Threading.Tasks;
    using Figlut.Server.Toolkit.Utilities.SettingsFile;

    #endregion //Using Directives

    public class AgentsSettings : Settings
    {
        #region Properties

        #region Database Settings

        /// <summary>
        /// The connection string to the SQL Server database holding demo data for the agents.
        /// </summary>
        public string DatabaseConnectionString { get; set; }

        /// <summary>
        /// The database command timeout to the SQL Server database holding the demo data for the agents.
        /// </summary>
        public int DatabaseCommandTimeout { get; set; }

        #endregion //Database Settings

        #endregion //Properties

        #region Methods

        public AgentsSettings CreateDefaultSettings()
        {
            return new AgentsSettings()
            {
                DatabaseConnectionString = "Enter connection string here",
                DatabaseCommandTimeout = 30000
            };
        }

        #endregion //Methods
    }

   `

