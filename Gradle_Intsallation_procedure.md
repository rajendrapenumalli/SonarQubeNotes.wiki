### Prerequisites
```
$ java -version`
  java version "1.8.0_121"`
```


***

### Install Gradle
```
Download gradle binary using cmd:  wget https://services.gradle.org/distributions/gradle-5.5.1-bin.zip

$ mkdir /opt/gradle
$ unzip -d /opt/gradle gradle-5.5.1-bin.zip
$ ls /opt/gradle/gradle-5.5.1
```

### Configure your PATH environment variable
```
$ export PATH=$PATH:/opt/gradle/gradle-5.5.1/bin
```

### Verify Gradle Version

```
$ gradle -v

------------------------------------------------------------
Gradle 5.5.1
------------------------------------------------------------
```

### Gradle Wrapper


***


### Installing Docker On Ubuntu

* sudo apt-get update
* sudo apt-get remove docker docker-engine docker.io
* sudo apt install docker.io
* sudo systemctl start docker
* sudo systemctl enable docker
* docker --version

* Add the docker group if it doesn't already exist:

     *  _**sudo groupadd docker**_

*  Add the connected user "$USER" to the docker group. Change the user name to match your preferred user if you do not want to use your current user:

     *  **_sudo gpasswd -a $USER docker_**

* Either do a _**newgrp docker**_ or log out/in to activate the changes to groups, Run Test Container to check if you can run docker without sudo.

     *  **_docker run hello-world_**





