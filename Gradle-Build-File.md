Gradle Build File

Default Name: build.gradle

build.gradle file contains 
   * plugins <optional>
   * properties <optional and can be referenced from external gradle.properties file>
   * dependencies <optional>
   * tasks <must>

### About Gradle Tasks
Each Gradle tasks contains a lifecycle (with multiple phases)
  * Configuration Phase
  * Initialisation Phase
  * Methods that will call in the first and last with method body

### build. gradle file Samples

#### Sample-1  

     task hello {
           println 'Hello Gradle'
     }

#### Sample-2 with setup method

    task hello {
         doFirst {
              println " Sett Up Method"
         }
      }

#### Sample-3 with teardown method

    task hello {
         doLast {
              println " teardown Up Method"
         }
      }

#### Sample-4 with setup and teardown method

    task hello {
         doFirst {
              println " Sett Up Method"
         }

         doLast {
              println " teardown Up Method"
         }
      }

##### Running task : gradle -q hello

#### Gradle Project 
   * By default, Gradle uses the directory name as project name. 
   * It can be changed by creating a settings.gradle file in the directory which specifies the project name.

#### settings.gradle file Contents
     rootProject.name ='com.demo.gradle.first'


#### build.gradle file contents 
     description ="""
                  Example project for a Gradle build

                  Project name: ${project.name}

                  More detailed information here... """
     task hello {
               doLast {
               println 'Hello Gradle'
           }
     }

##### This file can be executed 'gradle project' command