Plugins for XNAT versions 1.8+ have transformed from simple .jar installations to external [container service](https://wiki.xnat.org/container-service/). They are intended to be run via docker and on external dedicated Docker/Kubernetes swarms. 

## BOLDQC
Harvard NRG has created there own Docker container called [boldqc](https://github.com/harvard-nrg/boldqc) which they have been running from their own compute clusters (SLURM, PBS, & LSF). They use a system of control and submission scripts called [executors](https://github.com/harvard-nrg/executors).  

## XNAT's Container Service
[XNAT Container Service Docs](https://wiki.xnat.org/container-service)  
[Container Service Repo](https://github.com/NrgXnat/container-service)  
### Installing on XNAT2
`wget https://github.com/NrgXnat/container-service/releases/download/3.4.3/container-service-3.4.3-fat.jar`  
`sudo mv container-service-3.4.3-fat.jar /data/xnat/home/plugins/`  
`sudo systemctl restart tomcat`  
`sudo tail -f /var/log/tomcat/catalina.2024-07-10.log`    
### MRIQC via Container Service
This is exactly what we would like and requires for using MRIQC on the XNAT archived data. [MRIQC Container Service](https://wiki.xnat.org/container-service/setup-commands)  