The following settings can be configured for the Pigeon Voice Server using the Pigeon Voice Manager:

* **Application:** generic settings related to the Pigeon Voice Server.
  - **Application Name:** The name of the application which will be displayed on the root URI.
* **Logging:**: settings related to logging to a text file, the console, Windows Event Viewer or in the PigeonVoice database.
  - **LogToFile:** Whether or not to log to a text log file in the executing directory.
  - **LogToWindowsEventLog:** Whether or not to log to the Windows Event Log.
  - **LogToConsole:** Whether or not to log to the console, which can be seen when running the server as a console application.
  - **LogFileName:** The name of the text log file to log to. The log file is written in the executing directory.
  - **EventSourceName:** The name of the event source to use when logging to the Windows Event Log.
  - **EventLogName:** he name of the Windows Event Log to log to.
  - **LoggingLevel:** The extent of messages being logged: None = logging is disabled, Minimum = logs server start/stop and exceptions, Normal = logs additional information messages, Maximum = logs all requests and responses to the server.
  - **LogToDatabase:** Whether or not to log errors, requests and responses to the server database.