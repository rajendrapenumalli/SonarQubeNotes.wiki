### Prerequisites
```
$ java -version`
  java version "1.8.0_121"`
```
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


### Installing Docker On Ubuntu

* sudo apt-get update
* sudo apt-get remove docker docker-engine docker.io
* sudo apt install docker.io
* sudo systemctl start docker
* sudo systemctl enable docker
* docker --version






