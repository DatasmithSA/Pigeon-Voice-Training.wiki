The Pigeon Voice Server allows you to view the currently connected devices via Internet Explorer, by visiting the following URL of the REST API: **http://127.0.0.1/PigeonVoice/ConnectedDevices** (127.0.0.1 can be replaced in the URL with the hostname or IP address of the machine running the Pigeon Voice Server). The Pigeon Voice REST API will return a JSON response.

**N.B. The list of devices is cached in memory and therefore the Pigeon Voice Server must be running in order to return the list of devices connected. Restarting the Pigeon Voice Server will clear this list of devices cache.**

[[/images/Pigeon-Voice-View-Connectd-Devices.png]]
