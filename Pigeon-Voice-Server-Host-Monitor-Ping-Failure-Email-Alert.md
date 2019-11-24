The Host Monitor Job can be used to identify and diagnose network failures between Pigeon Voice Server and a host, such as a WMS. Can configured to ping a host (e.g. WMS), log the replies and trigger email alerts based on a ping failure threshold.

One can set the number of pings to perform per execution of the Host Monitor Job. For example the Host Monitor should ping the host (e.g. WMS) 10 times every 30 seconds. An email alert failure threshold can also be set to determine when to trigger an email. For example if the threshold is 5, it will fire off an email alert if 5 or more pings out of the 10 failed. 

Below is a sample email alert that was sent where more than 5 pings failed out of 10. Which would be a a good indication that the network is down or unstable.

_Pigeon Voice Server - Host Monitor - Ping Failure_

_*** Host Monitor Settings ***_

        _Host Monitor Job Execution Interval: 10000ms_

        _Ping Requests Per Job Execution: 10_

        _Email Alert Failure Threshold: 5_

_*** Ping Request ***_

        _Ping Host: 192.168.8.104_

        _Ping Request TTL: 128_

        _Ping Request Don't Fragment: True_

        _Ping Request Timeout: 1000ms_

        _Ping Request Data: Pigeon Voice Server ICMP echo!!!_

_*** Ping Response Results ***_

        _Succeeded: 4_

        _Failed: 6_

_*** Ping Replies ***_
        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Failure : Reply from 192.168.8.104 : Status=TimedOut_

        _Success : Reply from 192.168.8.104 (192.168.8.104) : Status=Success : Trip=81ms : TTL=64 : Dont Fragment=True : Buffer Size=32_

        _Success : Reply from 192.168.8.104 (192.168.8.104) : Status=Success : Trip=5ms : TTL=64 : Dont Fragment=True : Buffer Size=32_

        _Success : Reply from 192.168.8.104 (192.168.8.104) : Status=Success : Trip=4ms : TTL=64 : Dont Fragment=True : Buffer Size=32_

        _Success : Reply from 192.168.8.104 (192.168.8.104) : Status=Success : Trip=6ms : TTL=64 : Dont Fragment=True : Buffer Size=32_


_Email originated from host: WORKGROUP\PAULKOLOZSV38D1_