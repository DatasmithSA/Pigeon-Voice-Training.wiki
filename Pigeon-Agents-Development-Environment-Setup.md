After acquiring all the prerequisites mentioned under [Development System Requirements](Pigeon-Agents-Development-System-Requirements), you will need to start installing and setting up the development environment. After acquiring and setting up a development PC with Windows, install and configure the rest of the components:

1. **Database Setup**:
  - Install Microsoft SQL Server
  - Using Microsoft SQL Server Management Studio, restore the PigeonVoice.bak database to be hosted by your installed instance of Microsoft SQL Server.
  - Create a Login on Microsoft SQL Server that will grant the Pigeon Voice Server access to the database.
2. ***Pigeon Voice Server:** 
   - Installation: follow the steps as outlined in the [Installation](Pigeon-Voice-Server-Installation) procedure to install the Pigeon Voice Server.
   - Configuration: follow the steps as outlined in the [Configuration](Pigeon-Voice-Server-Configuration) procedure to configure at the very least the connection string to the database.
4. **Visual Studio**: install your preferred version of Microsoft Visual Studio that is compatible with development targeting the .NET Framework 4.5. You maybe required to install the .NET Framework 4.5 prior to installing Visual Studio 2017.
5. 
