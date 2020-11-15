# OSSEC Manual
* [Manual](https://www.ossec.net/docs)
# Architecture
* The OSSEC server, or server hosts the OSSEC application and stores the logs, configurations, and rules.
* The Agents connect to the OSSEC server and send over logs and information.
## Required ports for communication
* Syslog mode uses 514/UDP
* Secure mode uses 1514/UDP
* [Source](https://www.ossec.net/docs/docs/manual/agent/communication.html)
