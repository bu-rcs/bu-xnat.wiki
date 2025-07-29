For reference, XNAT-2 refers to xnat2.bu.edu.

Also refer to the official [XNAT website's installation guide](https://wiki.xnat.org/documentation/xnat-installation-guide).

# Pre-req Software
- ### Java
  - java 1.8.0_402

- ### Tomcat
  - tomcat 9.0.62

- ### Postgres
  - postgres 13.11

# Configure Postgres
- initialize
```
sudo su - postgres
postgresql-setup -- initdb
logout
```
- turn on service as root
```
sudo systemctl restart postgresql.service
sudo systemctl enable postgresql.service
```
- create database called xnat
```
sudo su - postgres
createuser --createdb xnat
createdb --owner=xnat xnat;
```
- create database password (mitch's personal project name)
```
psql
\password xnat
ozymandias
ozymandias
\q
logout
```
- restart postgresql service
```
sudo systemctl restart postgresql.service
```
# Configure Tomcat
- The xnat user & group are defined in AD, do not add a local user with that name!
 
- set tomcat.conf user and groups for xnat
```
cd /etc/tomcat/
sudo cp tomcat.conf tomcat.conf.orig
sudo nano tomcat.conft
```
- inside the tomcat.conf file:  
`TOMCAT_USER=xnat`  
`TOMCAT_GROUP=xnat`  
`# TOMCATS_BASE="/var/lib/tomcats/"`  
`CATALINA_BASE="/usr/share/tomcat"`  
`export CATALINA_OPTS="${CATALINA_OPTS} -Dxnat.home=/data/xnat/home -Xms512m -Xmx4g -XX:+UseConcMarkSweepGC -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000"`  
`JAVA_OPTS="-Djavax.sql.DataSource.Factory=org.apache.commons.dbcp.BasicDataSourceFactory -Djava.awt.headless=true"`  
- update the unit file for tomcat.service
```
cd /usr/lib/systemd/system/
sudo nano tomcat.service
```
- inside the tomcat.service file:  
`User=xnat`  
`Group=xnat`  
`ReadWritePaths=/data/xnat/`  
`Environment="CATALINA_OPTS=-Dxnat.home=/data/xnat/home -Xms512m -Xmx4g -XX:+UseConcMarkSweepGC -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000"`  
- reload the new tomcat config
```
sudo systemctl daemon-reload
```
- change ownership to xnat user
```
sudo chown -RL --dereference xnat.xnat /usr/shar/tomcat
sudo chown --no-dereference xnat.xnat /usr/share/tomcat/*
```
- check that ownerships are set to xnat xnat appropriately
```
sudo ls -ld /var/lib/tomcat /var/lib/tomcat/* /etc/tomcat /var/log/tomcat /var/cache/tomcat
```
- the following needed to be manually adjusted
```
sudo chown -RL --dereference xnat.xnat /var/cache/tomcat
sudo chown -RL --dereference xnat.xnat /var/lib/tomcat
sudo chown -RL --dereference xnat.xnat /var/log/tomcat
```
# Make XNAT Destination
- create the xnat/home folder set
```
sudo mkdir -p /data/xnat/home/config
sudo mkdir /data/xnat/home/logs
sudo mkdir /data/xnat/home/plugins
sudo mkdir /data/xnat/home/work
```
- create the xnat/data folder set
```
sudo mkdir /data/xnat/archive
sudo mkdir /data/xnat/build
sudo mkdir /data/xnat/cache
sudo mkdir /data/xnat/fileStore
sudo mkdir /data/xnat/ftp
sudo mkdir /data/xnat/inbox
sudo mkdir /data/xnat/prearchive
```
- grant ownership of folders to tomcat service user xnat.xnat
```
sudo chown -R xnat:xnat /data
```
# Configure XNAT
- create the xnat config properties file
```
sudo touch /data/xnat/home/config/xnat-conf.properties
sudo nano /data/xnat/home/config/xnat-conf.properties
```
- inside the xnat-conf.properties file:  
`datasource.driver=org.postgresql.Driver`  
`datasource.url=jdbc:postgresql://localhost/xnat`  
`datasource.username=xnat`  
`datasource.password=ozymandias`  
`hibernate.dialect=org.hibernate.dialect.PostgreSQL9Dialect`  
`hibernate.hbm2ddl.auto=update`  
`hibernate.show_sql=false`  
`hibernate.cache.use_second_level_cache=true`  
`hibernate.cache.use_query_cache=true`  
# Install XNAT Webapp
- retrieve latest war file (1.8.9.2)
```
cd ~
wget https://api.bitbucket.org/2.0/repositories/xnatdev/xnat-web/downloads/xnat-web-1.8.9.2.war
```
- stop tomcat service
```
sudo service tomcat stop
```
- rename war file so it's available at server root path
```
mv xnat-web-1.8.9.2.war ROOT.war
```
- move war file to tomcat webapps
```
sudo mv ROOT.war /var/lib/tomcat/webapps
```
- change ownership of war file to xnat xnat
```
sudo chown xnat:xnat /var/lib/tomcat/webapps/ROOT.war 
```
- start tomcat and monitor catalina until it's succesful
```
sudo systemctl enable tomcat
sudo service tomcat start
systemctl status tomcat
sudo tail -f /var/log/tomcat/catalina.2024-03-02.log
```
# Install & Configure NGINX
- install
```
sudo dnf install nginx
y
```
- backup the default configuration file
```
sudo cp nginx.conf nginx.conf.org
```
- edit the configuration file
```
sudo nano /etc/nginx/nginx.conf
```
- inside the nginx.conf file:  
`    server {`  
        `listen          80 default_server;`  
        `server_name     xnat2.bu.edu;`  
        `location / {`  
                `root /var/lib/tomcat/webapps/ROOT;`  
                `proxy_pass http://localhost:8080;`  
                `proxy_redirect http://localhost:8080 $scheme://localhost;`  
                `proxy_set_header Host $host;`  
                `proxy_set_header X-Real-IP $remote_addr;`  
                `proxy_set_header X-Forwarded-Host $host;`  
                `proxy_set_header X-Forwarded-Server $host;`  
                `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`  
                `proxy_set_header X-Forwarded-Proto $scheme;`  
                `proxy_connect_timeout 150;`  
                `proxy_send_timeout 100;`  
                `proxy_read_timeout 100;`  
                `proxy_buffers 4 32k;`  
                `client_max_body_size 0;`  
                `client_body_buffer_size 128k;`  
        `}`  
        `access_log /var/log/nginx/xnat.access.log;`  
        `error_log /var/log/nginx/xnat.error.log;` 
- enable and restart nginx
```
sudo systemctl enable nginx
sudo service nginx start
systemctl status nginx
```
# Configure Firewall
- open ports
```
sudo cat /etc/firewalld/zones/public.xml
```
- inside the public.xml file:
`<?xml version="1.0" encoding="utf-8"?>`  
`<zone>`  
  `<short>Public</short>`  
  `<description>For use in public areas. You do not trust the other computers on networks to not harm your computer. Only selected incoming connections are accepted.</description>`  
  `<service name="dhcpv6-client"/>`  
  `<service name="cockpit"/>`  
  `<port port="80" protocol="tcp"/>`  
  `<port port="443" protocol="tcp"/>`  
  `<port port="8080" protocol="tcp"/>`  
  `<port port="8443" protocol="tcp"/>`  
  `<forward/>`  
`</zone>`  
