# Summary
## Installing Graylog via Yum 
* Install prerequisites
  - ```yum install java-1.8.0-openjdk-headless.x86_64```
* Add the mongodb repository 
  - ```wget https://raw.githubusercontent.com/SirSertile/sec350final/main/mongodb-org-4.4.repo```
  - Move this file to /etc/yum.repos.d/
* Install mongodb
  - ```yum install -y mongodb-org```
* Add the graylog repository config and install graylog 
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.0-repository_latest.rpm
sudo yum update && sudo yum install graylog-server
```
