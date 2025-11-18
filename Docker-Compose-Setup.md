# Containerized XNAT

Since XNAT version 1.7.6, the XNAT developers have been distributing a containerized version of XNAT:

[https://github.com/NrgXnat/xnat-docker-compose](https://github.com/NrgXnat/xnat-docker-compose)

This containerized version of XNAT utilizes [docker compose](https://docs.docker.com/compose/). Docker compose is a docker tool for running applications that span multiple docker containers. The contained version of XNAT is composed of three docker containers:

1. xnat-web -- a container that runs tomcat + XNAT web application.
2. xnat-db -- a container that runs postgres for the XNAT database.
3. xnat-nginx -- a container that runs nginx -- a web proxy that sits in front of xnat-web.

## Why containerized XNAT?

Containerized XNAT is preferable to installing XNAT within a VM for two reasons. 

### Reason 1

XNAT requires some custom environmental setup in order to run (see the "Install of XNAT-2" page of this wiki). Part of the setup for XNAT involves changing the ownership of several directories that by default are owned by the tomcat user to the xnat user. This change of ownership appears to break every time IS&T updates tomcat, leading XNAT to crash. A containerized version of XNAT has the advantage of being segregated from the surrounding system, giving us greater control of the environment in which XNAT operates.

### Reason 2

A containerized version of XNAT allows us to -- if desired -- "freeze" XNAT within a certain specific software stack. For example, we can specify a specific version of XNAT, a specific version of tomcat, a specific version of postgres, and a specific version of nginx and we can allow XNAT to live in this specific state for as long as we would like. It also allows us to port the XNAT application to another VM if we desired in the future.

As of this writing, Stephanie McMains (head the CILSE Cognitive Neuroimaging Center) would like to take the original version of XNAT (originally hosted at xnat.bu.edu) and do this type of "moonlighting" or "archiving" of it.

## How containerized XNAT?

To set up XNAT within a contained environment, you need to follow these steps:

### Step 1: clone the repository

Find the release/tag within the xnat-docker-compose GitHub repository that matches the version of XNAT you are looking to install. As of this writing, the xnat-docker-compose Github repository has releases for 1.8.9.1, 1.9.2, and 1.9.2.1 and tags for 1.8.1, 1.8.0, 1.7.6, and 1.7.5.3. 

The important thing to note here is that the xnat-docker-compose GitHub repository provides a template for creating a blank "vanilla" XNAT setup. What I will be describing here is the process of editing this setup in order to replicate a preexisting XNAT setup -- if you would like to start from scratch, follow the instructions are is in the readme for xnat-docker-compose.

In this example, we will be illustrating this process by creating a containerized version of the old xnat.bu.edu database running XNAT 1.8.9.1:

```
git clone --branch 1.8.9.1 --single-branch https://github.com/NrgXnat/xnat-docker-compose.git
cd xnat-docker-compose
```

### Step 2: edit the .env file

In the second step, we will create a copy of the default.env file and filling it in with the values that we need to replicate our production XNAT setup. This file gets used by docker compose to define a series of environmental variables that get used throughout the docker compose setup process.

```
# create a copy called .env
cp default.env .env

# edit the fields using your preferred text editor
nano .env
```

Please see the [section of the README](https://github.com/NrgXnat/xnat-docker-compose?tab=readme-ov-file#xnat-configuration) that describes these variables.

Below is what this file looks like for our example:

```
> cat .env
XNAT_VERSION=1.8.10.1
PG_VERSION=13-alpine
NGINX_VERSION=1.29.0-alpine-perl

XNAT_MIN_HEAP=512m
XNAT_MAX_HEAP=4g
XNAT_SMTP_ENABLED=false
XNAT_SMTP_HOSTNAME=fake.fake
XNAT_SMTP_PORT=
XNAT_SMTP_AUTH=
XNAT_SMTP_USERNAME=
XNAT_SMTP_PASSWORD=
XNAT_SMTP_START_TLS=
XNAT_DATASOURCE_ADMIN_PASSWORD=xnat123456789abcdef0
XNAT_DATASOURCE_DRIVER=org.postgresql.Driver
XNAT_DATASOURCE_NAME=xnat
XNAT_DATASOURCE_USERNAME=xnat
XNAT_DATASOURCE_PASSWORD=ozymandias
XNAT_DATASOURCE_URL=jdbc:postgresql://xnat-db/xnat
XNAT_ACTIVEMQ_URL=tcp://xnat-activemq:61616
XNAT_ACTIVEMQ_USERNAME=write
XNAT_ACTIVEMQ_PASSWORD=password
TOMCAT_XNAT_FOLDER=ROOT
XNAT_ROOT=/data/xnat
XNAT_HOME=/data/xnat/home
XNAT_EMAIL=kkurkela@bu.edu
XNAT_HOST=http://localhost:8081
XNAT_SITE_URL=http://localhost:8081
```

### Step 3: edit the docker-compose.yml file

We need to make some edits to the docker-compose.yml file.

The docker-compose.yml file is the master file controlling all aspects of our docker compose application.

There are a few important edits that we need to make to this default docker-compose.yml file in order to get it to match the production environment that we are looking to replicate.

Below are the changes necessary for the **xnat-web** service. I removed the 8104 port exposure and I mapped in only the necessary directories from the xnat2.bu.edu production environment, including the plugins, config/auth, archive, prearchive, cache, and build directories. I also made sure that the XNAT_HOST and XNAT_SITE_URL environmental variables are in the xnat-web docker container (see the .env file section above).

```
         XNAT_ROOT: ${XNAT_ROOT}
         XNAT_HOME: ${XNAT_HOME}
         XNAT_EMAIL: ${XNAT_EMAIL}
-    ports:
-      - 8104:8104
     networks:
       - xnat-network
     volumes:
-      - ./xnat/plugins:${XNAT_HOME}/plugins
-      - ./xnat-data/home/logs:${XNAT_HOME}/logs
-      - ./xnat-data/archive:${XNAT_ROOT}/archive
-      - ./xnat-data/build:${XNAT_ROOT}/build
-      - ./xnat-data/cache:${XNAT_ROOT}/cache
+      - /data/xnat/home/plugins:${XNAT_ROOT}/home/plugins
+      - /data/xnat/home/config/auth:${XNAT_ROOT}/home/config/auth
+      - /data/xnat/archive:${XNAT_ROOT}/archive
+      - /data/xnat/prearchive:${XNAT_ROOT}/prearchive
+      - /data/xnat/cache:${XNAT_ROOT}/cache
+      - /data/xnat/build:${XNAT_ROOT}/build
       - /var/run/docker.sock:/var/run/docker.sock
     depends_on:
       - xnat-db
     environment:
       - CATALINA_OPTS=-Xms${XNAT_MIN_HEAP} -Xmx${XNAT_MAX_HEAP} -Dxnat.home=${XNAT_HOME}
       - XNAT_HOME=${XNAT_HOME}
+      - XNAT_HOST=${XNAT_HOST}
+      - XNAT_SITE_URL=${XNAT_SITE_URL}
```

I also added a new service that only gets invoked once -- **xnat-db-restore**. This service modifies a running xnat-db container by restoring an postgres database from a backup file that gets mapped into this container. More on the restore_db.sh script will be added below.

```
+  xnat-db-restore:
+    image: postgres:${PG_VERSION} # Use the same postgres image as your database
+    networks:
+      - xnat-network
+    depends_on:
+      xnat-db:
+        condition: service_started # Ensures xnat-db container is running
+    volumes:
+      - ./postgres-backup:/backups # Mount a local directory containing your backup file
+      - ./restore_db.sh:/usr/local/bin/restore_db.sh # Mount your script into the container
+    environment:
+      - PGPASSWORD=${XNAT_DATASOURCE_ADMIN_PASSWORD} # Password for the 'postgres' superuser
+      - XNAT_DATASOURCE_NAME=${XNAT_DATASOURCE_NAME}
+      - XNAT_DATASOURCE_USERNAME=${XNAT_DATASOURCE_USERNAME}
+    entrypoint: ["/usr/local/bin/restore_db.sh"] # Execute the mounted script
+    profiles: ["restore"] # This service will only run when the 'restore' profile is active
+    restart: "no" # This service should not restart after it completes
```

### Step 4: Create a backup of the production environment's postgres database

We need to create a backup of the production XNAT's postgres database that we can later restore within our containerized XNAT setup.

Below is how you would go about creating that backup.

The postgres database on xnat2.bu.edu has a database called "xnat" owned by the user "xnat". See the wiki page on the xnat2 install in this wiki.

```
# create a directory within our xnat-docker-compose working directory to store the postgres backup
mkdir postgres-backup

# create a backup of the postgres database and put it somewhere where we can pull it into the xnat-db docker container
pg_dump --no-owner --no-privileges -Fc -U xnat xnat > postgres-backup/snapshot.dump
```

### Step 5: Create a bash script to restore

Last but not least, we need to write a bash script that restores the postgres database from the production environment. Below is that bash script:

```
> cat restore_db.sh
#!/bin/bash
set -e # Exit immediately if a command exits with a non-zero status

BACKUP_FILE="/backups/snapshot.dump" # Make sure this matches your backup file name
export PGUSER="postgres" # pg_restore runs as postgres superuser
export PGDATABASE="${XNAT_DATASOURCE_NAME}" # Assumes XNAT_DATASOURCE_NAME is set in environment
export XNAT_USER="${XNAT_DATASOURCE_USERNAME}"
export XNAT_PASS="${XNAT_DATASOURCE_PASSWORD}"

# wait for xnat-db to spin up
echo "Waiting for xnat-db to be ready..."
until pg_isready -h xnat-db -p 5432 -U postgres; do
  echo "xnat-db not yet ready... waiting"
  sleep 2
done
echo "xnat-db is ready. Starting restore..."

# drop the default/vanilla XNAT database that comes by default in xnat-db
#dropdb -U "${PGUSER}" "${PGDATABASE}"

# create a new user
#psql -U "${PGUSER}" -c "CREATE USER ${XNAT_USER} WITH PASSWORD ${XNAT_PASS}"

# create new database
#createdb -U postgres --owner="${XNAT_USER}" "${PGDATABASE}"

# restore from backup
pg_restore \
  --verbose \
  --role "${XNAT_DATASOURCE_USERNAME}" \
  --dbname "${XNAT_DATASOURCE_NAME}" \
  -h xnat-db \
  -p 5432 \
  -U "${PGUSER}" \
  -d "${PGDATABASE}" \
  "${BACKUP_FILE}"

echo "Database schema and data restore complete."

exit 0
```

### Step 6

Run the following commands to spin up the blank "vanilla" containerized XNAT:

```
# spin up the xnat-web, xnat-db, and xnat-nginx services.
# NOTE: if there is no postgres database present in the directory that gets mounted into xnat-db a new "vanilla" database gets created
docker compose up xnat-web xnat-db xnat-nginx -d

# run the xnat-db-restore service to restore the XNAT postgres database from a backup
docker compose --profile restore run --rm xnat-db-restore
```