Plugins for XNAT versions 1.8+ have transformed from simple .jar installations to external [container service](https://wiki.xnat.org/container-service/). They are intended to be run via docker and on external dedicated Docker/Kubernetes swarms. 

## SCC Job Scheduling
Mike has enabled job submission from the xnat2.bu.edu host. This is set on a per-user basis. To enable additional users, please following instructions in the following README (on xnat2):  
`/usr/local/sge/README`

## Relevant Containers
[MRIQC](https://mriqc.readthedocs.io/en/latest/index.html) is a specialized quality-control software for brain MRI. While the more popular FMRIPrep pipeline is capable of running most functionality of MRIQC, it is mainly geared towards the first step of MRI analysis, preprocessing. The developers (Poldrach lab) felt there was enough demand for a dedicated tool for quality-control only, and therefore spun up MRIQC as a new child-project.

[BOLDQC](https://boldqc.readthedocs.io/en/latest/) on the other hand, is a Harvard replication of MRIQC that is particularly tuned for incorporation into their XNAT ecosystem. This means less advanced features as MRIQC but additional features for XNAT communication. 

BU CNC researchers who are currently interested in quality-control metrics for their MRI data use MRIQC or FMRIPREP. Users will automatically get much of the quality-control output by simply running a full FMRIPrep process and therefore likely never even touch MRIQC. 

It seems from a development standpoint for the BU CNC XNAT2 system, MRIQC is perfectly servacble replacement for BOLDQC in terms of generating the desired output. MRIQC is available as a module on the SCC with examples, input data, and test directory. Please refer to the latest install:

`/share/pkg.8/mriqc/24.0.0 `

## BOLDQC
Harvard NRG has created there own Docker container called [boldqc](https://github.com/harvard-nrg/boldqc) which they have been running from their own compute clusters (SLURM, PBS, & LSF). They use a system of control and submission scripts called [executors](https://github.com/harvard-nrg/executors).  

## XNAT's Container Service
[XNAT Container Service Docs](https://wiki.xnat.org/container-service)  
[Container Service Repo](https://github.com/NrgXnat/container-service)  
### Installing on XNAT2
(new version 3.5.0, installed 8/26/2024)
```
# make yourself the xnat user so file ownership is correct
sudo su xnat
cd /data/xnat/home/plugins/
# Move the existing jar away from here
mv container-service-*.jar ~
# download
wget https://api.bitbucket.org/2.0/repositories/xnatdev/container-service/downloads/container-service-3.5.0-fat.jar
# exit the xnat user
exit
# Now run sudo to restart tomcat.  
sudo systemctl restart tomcat
# follow the latest log to see if it looks like everything worked ok
sudo tail -f /var/log/tomcat/catalina.{LATEST}.log
```
### MRIQC via Container Service
This is exactly what we would like and requires for using MRIQC on the XNAT archived data. [MRIQC Container Service](https://wiki.xnat.org/container-service/setup-commands)  
### Filtering Scans for Container Service
[youtube demo](https://wiki.xnat.org/container-service/enabling-automated-commands-via-the-event-service)  
You can pull information from the dicom header to filter the inputs in the field "Event Payload Filter" in the **Create Event Subscription** window. The demo for this starts around 5:30 in the video, but the whole thing is only 9 minutes long. You can see that a combination of xnat tags and tags from the dicom itself are being passed to the container. 
