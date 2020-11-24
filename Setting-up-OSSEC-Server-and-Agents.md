# Summary
* Install the OSSEC Server
* Add Agents to the OSSEC Server
## Installation of OSSEC prereqs and repos
* Install the prerequisite packages with yum 
  - ```yum install zlib-devel pcre2-devel make gcc zlib-devel pcre2-devel sqlite-devel openssl-devel libevent-devel```
* Add the repository for OSSEC
  - ```wget -q -O - https://updates.atomicorp.com/installers/atomic | sudo bash```
## Installing OSSEC Server
* The OSSEC Server receives all the logs and organizes them
* There is one server for many agents
* Install OSSEC server with yum
  - ```yum install ossec-hids ossec-hids-server``` 
## Installing OSSEC Agent
* The OSSEC agent sends logs back to the server
* There are many agents for one server
* Installed on endpoints
* Install OSSEC agent with yum
  - ```yum install ossec-hids ossec-hids-agent``` 
