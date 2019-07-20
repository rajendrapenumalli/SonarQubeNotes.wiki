* When using the gradle command the first time a .gradle folder is created in the ${USER_HOME} directory.
* On Linux this is usually **/home/${yourUserName}/.gradle**
* On Windows this is usually **C:\Users\${yourUserName}\.gradle**
* this .gradle file contains
```
cd /home/raj/.gradle/

   raj@mylappy:~/.gradle$ ll`
   total 64`
   drwxr-xr-x  13 raj raj  4096 Jul 20 12:33 ./`
   drwxrwxrwx 107 raj raj 12288 Jul 20 12:37 ../`
   drwxr-xr-x   5 raj raj  4096 Jul 19 19:40 5.0/`
   drwxr-xr-x   4 root     root      4096 Jul 12 13:18 5.2.1/`
   drwxr-xr-x   2 raj raj  4096 Jul 19 19:40 buildOutputCleanup/`
   drwxr-xr-x   3 raj raj  4096 Mar  7 15:20 build-scan-data/`
   drwx------  10 raj raj  4096 May 15 17:20 caches/`
   drwxr-xr-x   7 raj raj  4096 Mar 19 15:45 daemon/`
   -rw-r--r--   1 root          Mar 19 16:08 gradle.properties ------->>> File Con be used to configure Local Repositories
   drwxr-xr-x   6 raj raj  4096 Mar 15 10:25 native/`
   drwxr-xr-x   5 raj raj  4096 Mar 19 15:45 notifications/`
   drwxr-xr-x   2 raj raj  4096 Mar 21 13:27 vcs-1/`
   drwxr-xr-x   2 raj raj  4096 Mar  7 15:56 workers/`
   drwxr-xr-x   3 raj raj  4096 Mar  7 14:44 wrapper/`
```