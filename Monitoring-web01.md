# Summary
## Installing Splunk Universal Forwarder
* wget the Splunk Universal Forwarder for Linux .rpm file
  - This did not work during testing, but you can download it to your mgmt01 box and scp it to the hosts
* Use rpm to install splunkforwarder
## Configuring Splunk Universal Forwarder
* Monitor the audit.log file
  - ```/opt/splunkforwarder/bin/splunk add forward-server 10.0.5.10:9997 -sourcetype linux:audit -index auditlogs```
## Creating a custom auditd.rules 
* Go to /etc/audit/audit.d/audit.rules
* Add these lines 
```
# Clears previously loaded rules
-D

# Create a buffer size
-b 320

# Monitor writing to the web root
-w /var/www/html/ -p wa -k web_root_altered
```
* Enable and restart auditd
## Organizing logs on the Splunk server
https://community.splunk.com/t5/Getting-Data-In/How-to-use-custom-index-for-Universal-Forwarder/m-p/65512
* Custom indices for the web server