The **Pigeon Voice Server** provides the following features:

* **Socket Server**: handling all the underlying TCP/IP communication between the voice device and server. Developers therefore do need to worry about working with sockets and the Vocollect proprietary LUT and ODR message formats.
* **REST Service**: handling all underlying HTTP communication between the voice device and server. Developers therefore do need to worry about working with or developing their own REST web services.
* **Vocollect Voice Client & Voice Catalyst Compatible**: Pigeon agents can handle requests from both Voice Applications (running on Voice Catalyst) or Tasks (running on Voice Client).
* **SDK**: the Pigeon Voice SDK allows for easy interaction with the Pigeon Voice Server, such as to handle message requests from voice devices by developing custom agents, or firing off emails alerts, or logging to the Pigeon database etc.