Enabling LDAPS in XNAT requires an [XNAT plugin](https://wiki.xnat.org/xnat-tools/xnat-ldap-authentication-plugin).

- get the jar file (plugin)
```
wget https://bitbucket.org/xnatx/ldap-auth-plugin/downloads/ldap-auth-plugin-1.1.0.jar
```
- shutdown tomcat
```
sudo service tomcat stop
```
- move jar file into the xnat plugin directory
```
sudo mv ~/ldap-auth-plugin-1.1.0.jar /data/xnat/home/plugins
```
- make the auth directory and properties file
```
sudo mkdir /data/xnat/home/config/auth
cd /data/xnat/home/config/auth
sudo touch ldaps-provider.properties
```
- inside the ldaps-provider.properties file:  
``name=BU CNC``  
``provider.id=ldaps``  
``auth.method=ldap``  
``address=ldaps://ad.bu.edu:636/dc=ad,dc=bu,dc=edu``  
``userdn=CN=xnat,OU=Service Accounts,dc=ad,dc=bu,dc=edu``  
``password=simpleHARDcomplicated1!``  
``search.base=ou=people``  
``search.filter=(sAMAccountName={0})``  
- start the tomcat service
```
sudo service tomcat start
```