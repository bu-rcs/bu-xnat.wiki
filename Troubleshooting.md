# This page contains troubleshooting instructions for common XNAT2 errors:

Problem: users cannot access the XNAT2 web interface (while on the BU network, they visit xnat2.bu.edu). The webpage will take a long time to load, stuck in a perpetual loading state in your web browser, eventually giving the user a webpage that looks like this:

![xnat2 nginx error screen](url)

I (Kyle Kurkela, author) do not entirely know the root cause of this error. This appears to happen fairly regularly. @Mike Dugan probably has a better idea of what is happening. What I think is going on is the other IS&T group that administers the xnat2.bu.edu Virtual Machine updates tomcat and breaks our custom setup for this machine.

Solutions:

Check that the tomcat service is running using this command to check it status:

```
sudo systemctl status tomcat
```

![tomcat service status](url)

Check the tomcat logs using this command:

```
sudo journalctl -u tomcat.service -f
```

![tomcat service logs](url)


What you can see in this example is that although the tomcat service is running, there is clearly some critical errors that must be addressed. The logs indicate a permissions issue: tomcat cannot access this file `/usr/share/tomcat/conf/tomcat-users.xml`.

```
ls -l /usr/share/tomcat/conf/tomcat-users.xml
-rw-r----- 1 root tomcat 3231 Aug 17 16:09 /usr/share/tomcat/conf/tomcat-users.xml
```