This page contains troubleshooting instructions for common XNAT2 errors:

## Problem: users cannot access the XNAT2 web interface (while on the BU network, they visit xnat2.bu.edu). The webpage will take a long time to load, stuck in a perpetual loading state in your web browser, eventually giving the user an error webpage like this:

![xnat2 nginx error screen](https://github.com/bu-rcs/bu-xnat/blob/main/xnat2_down.png)

or like this:

![xnat2 HTTP Status 404 -- Not Found](https://github.com/bu-rcs/bu-xnat/blob/main/xnat2_httpstatus404.png)

I (Kyle Kurkela, author) do not entirely know the root cause of this error. This appears to happen fairly regularly. @Mike Dugan probably has a better idea of what is happening. What I think is going on is the other IS&T group that administers the xnat2.bu.edu Virtual Machine updates tomcat and breaks our custom setup for this machine.

The main problem I see here is that we have customized the XNAT installation such that instead of running the XNAT application under the user "tomcat", we run it under the user/group xnat:xnat -- see the XNAT2 installation wiki page. The installation process involves changing the owner of all files and directories in /usr/share/tomcat FROM tomcat --> xnat:xnat.

### Solutions:

#### Step 1 Check the tomcat service 

Is the service running?

```
sudo systemctl status tomcat
```

![tomcat service status](https://github.com/bu-rcs/bu-xnat/blob/main/tomcat_status.png)

Are there any errors?

```
sudo journalctl -u tomcat.service -f
```

![tomcat service logs](https://github.com/bu-rcs/bu-xnat/blob/main/tomcat_logs.png)

What you can see in this example is that although the tomcat service is running, there is clearly some critical errors that must be addressed. The logs indicate a permissions issue: tomcat cannot access this file `/usr/share/tomcat/conf/tomcat-users.xml`.

```
ls -l /usr/share/tomcat/conf/tomcat-users.xml
-rw-r----- 1 root tomcat 3231 Aug 17 16:09 /usr/share/tomcat/conf/tomcat-users.xml
```

#### Step 2: Stop the tomcat service.

Stop the tomcat service:

```
sudo service tomcat stop
```

#### Step 3 Make sure key directories are owned by the xnat:xnat user:group.

Some update/other user changes ownership of some key directories back to the tomcat user:

```
sudo ls -ld /var/lib/tomcat /etc/tomcat /var/log/tomcat/ /var/cache/tomcat
drwxr-xr-x 4 root   tomcat   332 Sep 23 02:02 /etc/tomcat
drwxrwx--- 4 xnat   xnat      30 Aug 17 16:09 /var/cache/tomcat
drwxr-xr-x 3 root   tomcat    21 Aug 17 16:09 /var/lib/tomcat
drwxrwx--- 2 tomcat root   16384 Aug 17 16:09 /var/log/tomcat/
```

Change these directories so that they are owned by xnat:xnat

```
sudo chown -RL --dereference xnat.xnat /var/lib/tomcat /etc/tomcat/ /var/log/tomcat/ /var/cache/tomcat/
```

Check that we were successful:

```
sudo ls -ld /var/lib/tomcat /etc/tomcat /var/log/tomcat/ /var/cache/tomcat
drwxr-xr-x 4 xnat xnat   332 Sep 23 02:02 /etc/tomcat
drwxrwx--- 4 xnat xnat    30 Aug 17 16:09 /var/cache/tomcat
drwxr-xr-x 3 xnat xnat    21 Aug 17 16:09 /var/lib/tomcat
drwxrwx--- 2 xnat xnat 16384 Aug 17 16:09 /var/log/tomcat/
```

#### Step 4 Restart the tomcat service

```
sudo service tomcat start
```

Check the status of the tomcat service:

```
sudo systemctl status tomcat
```

Monitor catalina until it is successful. Replace with today's date where appropriate. Look for the last line to say "Server startup in [XXXX] milliseconds. Check for error messages.

```
sudo tail -f /var/log/tomcat/catalina.2025-11-03.log
```

The XNAT web interface should be accessible again.