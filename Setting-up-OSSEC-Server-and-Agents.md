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
* Run ```/var/ossec/bin/ossec-control start```
* Run the program at /var/ossec/bin/ossec-configure
  - Make sure to select server when prompted 
  - Do not use firewall drops
  - Follow the defaults for the rest of the options
* Open port 1514/udp on the firewall
### Installing OSSEC-WUI
* Install apache, git, and php
  - ```yum -y install git httpd php```
* Use git to pull down the ossec-wui repository
  - ```git clone https://github.com/ossec/ossec-wui.git```
* Move the ossec-wui repository to /var/www/html
* Run the setup.sh script in the folder
* Open port 80/tcp on the firewall
  - ```firewall-cmd --add-port=80/tcp --permanent```
  - ```firewall-cmd --reload```
* Enable and restart the httpd service 
  - ```systemctl enable httpd```
  - ```systemctl restart httpd```
## Installing OSSEC Agent
* The OSSEC agent sends logs back to the server
* There are many agents for one server
* Installed on endpoints
* Install OSSEC agent with yum
  - ```yum install ossec-hids ossec-hids-agent``` 
* Run ```/var/ossec/bin/ossec-control start```
* Run the program at /var/ossec/bin/ossec-configure
  - Make sure to select agent when prompted 
  - Do not use firewall drops
  - Follow the defaults for the rest of the option
* Open port 1514/udp on the firewall
## Add OSSEC Agents on log01
* Run /var/ossec/bin/manage_agents
* Select Add an Agent
* Fill in the details with that of your desired agent
* Run the program again and extract the key for your agent and write it to a file in the user's home directory 
  - ```./manage_agents -e (agent number) | tail -n 1 > /home/david/agentkey```
* Push it with SCP
  - ```scp agentkey (remote login)@(remote server)```
* cd to /var/ossec/bin and run this command to import the key
 - ```./manage_agents -i $( cat /home/david/agentkey)```
* Run ```/var/ossec/bin/ossec-control restart``` on the server and the agent
## Add OSSEC Agentless monitoring
* This should be done for your firewalls, fw-edge and fw-mgmt