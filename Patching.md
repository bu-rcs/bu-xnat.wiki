### XNAT Version Patch
To patch the XNAT service, it should only be a matter of downloading the new WAR file and replacing the current one. 
#### Politely Stop Services
  - turn off tomcat, postgresql, and nginx
```
sudo systemctl stop tomcat
sudo systemctl stop postgresql
sudo systemctl stop nginx
```
#### Download the patched WAR file
  - Can find latest WAR file here: https://www.xnat.org/download/
```
cd ~
wget https://api.bitbucket.org/2.0/repositories/xnatdev/xnat-web/downloads/xnat-web-1.8.9.2.war
```
#### Rename war file to ROOT.war so it's available at server root path
```
mv xnat-web-1.8.9.2.war ROOT.war
sudo mv ROOT.war /var/lib/tomcat/webapps
sudo chown xnat:xnat /var/lib/tomcat/webapps/ROOT.war 
```
#### Restart services and monitor Catalina until it's successful
```
sudo systemctl start tomcat
sudo systemctl start postgresql
sudo systemctl start nginx
```
- Can check the log for statup messege
```
sudo tail -f /var/log/tomcat/catalina.2024-03-02.log
```
### Mail service config
There was a misconfiguration in the mail system on the host xnat2. Mike investigated and fixed this 7/9/2024. This was not caused by the xnat system or initialization. 
