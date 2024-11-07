# VM Setup of Docker and Docker Swarm

## Docker
xnat2.bu.edu and xnat2-compute.bu.edu VMs have Docker installed by the Server Administration group. Version 27 as of Sept, 2024. This is compatible with the XNAT Container Service v3.5.0 or greater.

### Setup notes:
The "xnat" user needs to be added to the "docker" group on xnat2.bu.edu. The xnat user should be created on xnat2-compute with the same group/user id's as on xnat2. Per the [Docker docs](https://docs.docker.com/engine/swarm/swarm-tutorial/#open-protocols-and-ports-between-the-hosts) the following ports have been opened between these two VMs by Robert Pitkin:
* Port 2377 TCP for communication with and between manager nodes
* Port 7946 TCP/UDP for overlay network node discovery
* Port 4789 UDP (configurable) for overlay network traffic

## xnat2
Configure Docker to listen on a Unix socket and to TCP:
```
# edit /etc/systemd/system/multi-user.target.wants/docker.service
# Edit this line:
ExecStart=/usr/bin/dockerd -H unix:///var/run/docker.sock --containerd=/run/containerd/containerd.sock
```
We'll set up xnat2 as the Docker Swarm master, with xnat2-compute as the lone Swarm worker.  Following the Docker instructions:
```
# Run as the xnat user. The IP address is the address of xnat2 ("nslookup xnat2")
docker swarm init --advertise-addr 10.231.33.70
# This prints the instructions on joining a worker. The token is obscured.
# docker swarm join --token XYZ 10.231.33.70:2377
# To see the token:
docker swarm join-token manager
# Done with xnat2
```
## xnat2-compute
After creating the xnat user and adding it to the docker group, join the swarm:
```
# run as the xnat user
docker swarm join --token SWMTKN-1-3koj741zxgalfuu5kai8npoy2aat3z4dehzn9d0hoo750gniq9-3ef65vqyrg0izqt72wwkbutu4 10.231.33.70:2377
```

# XNAT Service Setup
* Go to Administer->Plugin Settings.
* Add a new Compute Backend. Choose Docker Swarm, and in the "Host Path" enter `unix:///var/run/docker.sock`. This will connect to the Docker service on xnat2 as a Swarm, and should let us execute containers on xnat2-compute.
TODO: Add more details here, plus screenshots.

