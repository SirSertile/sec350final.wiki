# Summary
## Installing splunk
* Use wget to pull down the file from the Splunk site
* Use rpm to install the package
  - ```rpm -ivh splunk-8.0.5.rpm```
* Start splunk
  - ```cd /opt/splunk/bin```
  - ```./splunk start --accept-license```
  - Note which port splunk's web interface is running on. Usually 8000
* Set splunk to run on boot
  - ```./splunk enable boot-start```
* Allow splunk through the firewall
* Test the functionality by visiting the log01 machine's port 8000 with a web browser on rw01