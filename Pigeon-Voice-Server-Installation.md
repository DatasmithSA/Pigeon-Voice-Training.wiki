[Contact](Contact) Datasmith for the latest version of the Pigeon Voice Server.
You will receive the following files:

* Pigeon Voice Server Installer:
  - Pigeon.Voice.Server.msi
  - setup.exe
* Pigeon Voice Database:
  - PigeonVoice.bak

**Pigeon Voice Server Installation**:
1. The installer must be executed in as an administrator. To start the installer, right click the "setup.exe" file and click "Run as administrator". 
2. Select all the default installation wizard's prompts, by clicking next on each screen.
[[/images/installation/01-PigeonVoiceServer-Installation.png]]
[[/images/installation/02-PigeonVoiceServer-Installation.png]]
[[/images/installation/03-PigeonVoiceServer-Installation.png]]
[[/images/installation/04-PigeonVoiceServer-Installation.png]]
3. Restore the PigeonVoice.bak database to Microsoft SQL Server. 
4. Create a Login on Microsoft SQL Server that will grant the Pigeon Voice Server access to the database.
5. Use the Pigeon Voice Manager as described in the [Configuration](Pigeon-Voice-Server-Configuration) page, to modify the Database Connection String on the Pigeon Voice Server in order to point it to the PigeonVoice database using the Login created in the previous step.

[[/images/manager/PigeonVoiceServer-Manager-Database.png]]