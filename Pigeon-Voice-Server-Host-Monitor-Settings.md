Settings related to the Host Monitor Job that can be configure to ping a host (e.g. WMS), log the replies and trigger email alerts:

* **Enable Host Monitor Job:** Whether or not the ping job is enabled to monitor a given host as being online or offline.
* **Host Monitor Job Execution Interval:** How often (in milliseconds) the host monitor should execute the ping requests to monitor the specified host.
* **Ping Requests Per Job Execution:** The number of ICMP echo messages (pings) to send every time the ping job executes at its interval. Maximum value is 10.
* **Enable Host Monitor Email Alerts:** Whether or not to enable email alerts on ping failures at the specified failure threshold.
