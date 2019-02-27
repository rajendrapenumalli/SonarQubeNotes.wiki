* Sonar is an open source code quality management tool
* SonarQube is a web-based application which is used for centralized management of code quality

![SonarQubeFlow](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/jenkins-makale-cizimi.jpg)

1. Jenkins
   1. Install Jenkins Plugin: SonarQube
   1. Jenkins Configuration
    Go to Manage Jenkins >>cofiguring the system, Search SonarQube servers section, 
    Check “Enable injection of SonarQube server” and click “Add a SonarQube installation” button




1. Sonar Qube Server

1. Build Software
1. Running tests with Jacoco test coverage report
1. Running SonarQube analysis
1. Pushing test result, test coverage report and SonarQube analysis report to SonarQube Server

1. Sonarqube Server
   1. Based on Plugins -40 Plugins Available

### SonarQube 7 Axes Cover:
* SonarQube used to analyze Java files
* SonarQube is an open platform to manage code quality. 
* 7 axes:  
   1. Duplicated code
   1. Coding standards
   1. Unit tests
   1. Complex code
   1. Potential bugs
   1. Comments
   1. Design and architecture

### Jenkins Plugins and Configuration



### Docker Image SonarQube Community
```
docker pull sonarqube 
docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube
```
Note: Docker image uses an embedded H2 database (not suitable for production)

### Configuring Sonar Qube Server
* Start sonar qube container instance
* Launch Application
* login with default credentials : admin/admin
![sonarqube_menu_bar.png](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/sonarqube_menu_bar.png)
* Go to Administrator Page(Last Item in Above menu bar)
* Create a new User

![Users_menu_item](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/Users_menu_item.png)

![Create_User](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/Create_User.png)

* Generate a token

![CreateToken](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/testcoeveragereport.png)

* Download SonarQube Java Plugin **Sonarjava** from https://docs.sonarqube.org/display/PLUG/Plugin+Library
![Sonarjava]

![Sonarplugin](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/https_docs.sonarqube.org_display_PLUG_Plugin_Library.png)
![sonarjavapluginpage](https://github.com/rajendrapenumalli/SonarQubeNotes/blob/master/sonarjavapluginpage.png)

### junit5-jacoco-build.gradle
```
apply plugin: 'jacoco'

jacoco {
    toolVersion = '0.7.9'
    applyTo junitPlatformTest
}

jacocoTestReport {
    afterEvaluate {
        classDirectories = files(classDirectories.files.collect {
            fileTree(dir: it, exclude: ['**/Main*'])
        })
    }
}

junitPlatformTest {
    jacoco {
        destinationFile = file("${buildDir}/jacoco/test.exec")
    }
}
```
### References:
1. https://www.sonarqube.org/downloads/
2. https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner+for+Jenkins#AnalyzingwithSonarQubeScannerforJenkins-GlobalConfiguration
3. https://www.sonarsource.com/products/codeanalyzers/sonarjava.html