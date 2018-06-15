The **Pigeon Voice Server** provides the following features:

* **Protocols:** 
  - **TCP/IP:** handling all the underlying TCP/IP communication between the voice device and server. Developers therefore do need to worry about working with sockets and the Vocollect proprietary LUT and ODR message formats.
  - **HTTP:** handling all underlying HTTP communication between the voice device and server. Developers therefore do need to worry about working with or developing their own REST API.
* **Vocollect Compatibility:** 
  - **Task Builder Tasks:** compatible with Tasks developed with Vocollect Task Builder running on Voice Client.
  - **Voice Artisan Voice Applications:** compatible with Voice Applications developed with Vocollect Voice Artisan.
  - **Voice Direct:** compatible with Vocollect's Voice Direct Task and Voice Application, thus allowing server side integrators to handle requests from Voice Direct.
* **SDK**: the Pigeon Voice SDK allows for easy interaction with the Pigeon Voice Server, such as to handle message requests from voice devices by developing custom agents, or firing off emails alerts, or logging to the Pigeon database etc.