# Summary
## Installing Splunk Universal Forwarder
* wget the Splunk Universal Forwarder for Linux .rpm file
  - This did not work during testing, but you can download it to your mgmt01 box and scp it to the hosts
* Use rpm to install splunkforwarder
* Start Splunk
  - ```/opt/splunkforwarder/bin/splunk start --accept-license```
## Configuring Splunk Universal Forwarder
* Add the forward server
  - ```/opt/splunkforwarder/bin/splunk add forward-server 10.0.5.10:9997```
* Open the /opt/splunkforwarder/system/local/inputs.conf file and enter these lines
```
[monitor:///var/log/audit/audit.log]
source = auditd
input = web_logs
```
   - This monitors the audit.log file with a custom source 
## Creating a custom auditd.rules 
* Go to /etc/audit/rules.d/audit.rules
* Add these lines 
```
# Clears previously loaded rules
-D

# Create a buffer size
-b 320

# Monitor writing to the web root
-w /var/www/html/ -p wa -k web_root_changed
```
* Generate the rules from audit.rules
  - ```augenrules --load```
## Organizing logs on the Splunk server
* Create an index called web_logs to receive the logs from web01
* Create an event by changing or adding a file to /var/www/html
* Find this log and extract the type field. 
* This is an important event, so make an alert for this 
  - Select Settings > Searches, Reports, and Alerts
  - Select New
  - Set the name to "Change to web01 /var/www/html"
  - Change the search to ```index="web_logs" type="PATH" name="/var/www/html*"```
  - Set the Alert Type to Real-time
  - Set the Trigger alert when field to Per-Result