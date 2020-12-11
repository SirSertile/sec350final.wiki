# Summary
## Install Sysmon
* Download Sysmon from the Sysinternals site
* Download the [SwiftOnSecurity sysmonconfig](https://github.com/SwiftOnSecurity/sysmon-config)
* Unzip the Sysmon file and run this command.
  - ```Sysmon.exe -i (config file.xml) -accepteula```
## Install Splunk Universal Forwarder
* Download the universal Forwarder 
* Run the installer
* Set the deployer and the receiving indexer to 10.0.5.10
  - Use the default ports
* Select the custom options
* Select Local Account
* Select all the check boxes for Windows Event Logs, Windows Performance, and Active Directory
* Set it to monitor the downloads folder
* Edit the file at C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
* Add these lines
```
[monitor://(Path to file to monitor)]
disabled = false
source = ImportantFilesVandalism
[WinEventLog://Microsoft-Windows-Sysmon/Operational]
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
```
  - This allows you to selectively monitor changes to a specific file
* Restart splunk
## Firewall Changes
* Set a rule on fw-edge to allow packets DMZ-to-LAN to 10.0.5.10:9997/tcp
* Set a rule on fw-edge to allow packets DMZ-to-LAN to 10.0.5.10:8089/tcp
* Set a rule on fw-edge to allow packets LAN-to-MGMT to 10.0.5.10:9997/tcp
* Set a rule on fw-edge to allow packets LAN-to-MGMT to 10.0.5.10:8089/tcp
## Installing Splunk plugin
* Install the Splunk add on for [Microsoft Sysmon](https://splunkbase.splunk.com/app/1914/)
## Creating an Alert
* Search for ```Host=USR01 source=ImportantFilesVandalism```
* Select Save as > Alert