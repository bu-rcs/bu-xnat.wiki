# Configuration of xnat2-compute

### Add the xnat user
Using sudo, create an xnat user with the same group and user ID as xnat on the xnat2 VM. Set to the same password as on xnat2 and then add user xnat to the Docker group:
```
sudo groupadd -g 56403 xnat
sudo useradd -g xnat -u 56403 xnat
sudo usermod –a –G docker xnat
```
### Docker Swarm connection
Now we should be able to connect to Docker Swarm over on xnat2:
```
# Get the token:  docker swarm join-token manager
docker swarm join --token XYZ 10.231.33.70:2377
```
 