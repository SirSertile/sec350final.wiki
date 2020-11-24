# Summary
* Install the OSSEC Server 
## Installation
* Install the prerequisite packages with yum 
  - ```yum install zlib-devel pcre2-devel make gcc zlib-devel pcre2-devel sqlite-devel openssl-devel libevent-devel```
* Add the repository for OSSEC
  - ```wget -q -O - https://updates.atomicorp.com/installers/atomic | sh```
* Install OSSEC with yum
  - ```yum install ossec-hids ossec-hids-server``` 
