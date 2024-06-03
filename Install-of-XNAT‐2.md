For reference, XNAT-2 refers to xnat2.bu.edu.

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
(mitch's personal project name)
(mitch's personal project name)
\q
logout
```
- restart postgresql service
```
sudo systemctl restart postgresql.service
```
# Configure Tomcat
- create the xnat user and group
```
sudo groupadd xnat
sudo useradd -m -g xnat -s /bin/bash xnat
```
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