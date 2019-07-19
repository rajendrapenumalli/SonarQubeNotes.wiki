
```
raj@123456:~/gradlepractice$ gradle init

Select type of project to generate:
  1: basic
  2: groovy-application
  3: groovy-library
  4: java-application
  5: java-library
  6: kotlin-application
  7: kotlin-library
  8: scala-library
Enter selection (default: basic) [1..8] 4

Select build script DSL:
  1: groovy
  2: kotlin
Enter selection (default: groovy) [1..2] 1

Select test framework:
  1: junit
  2: testng
  3: spock
Enter selection (default: junit) [1..3] 1

Project name (default: gradlepractice): MathOpeations
Source package (default: MathOpeations): com.livevox

BUILD SUCCESSFUL in 56s
2 actionable tasks: 2 executed
raj@123456:~/gradlepractice$ ll
total 56
drwxr-xr-x   6 rajendra rajendra  4096 Jul 19 20:02 ./
drwxrwxrwx 107 rajendra rajendra 12288 Jul 19 19:58 ../
-rw-r--r--   1 rajendra rajendra   944 Jul 19 20:02 build.gradle
drwxr-xr-x   7 rajendra rajendra  4096 Jul 19 20:01 .git/
-rw-r--r--   1 rajendra rajendra   103 Jul 19 20:02 .gitignore
drwxr-xr-x   3 rajendra rajendra  4096 Jul 19 20:02 gradle/
drwxr-xr-x   4 rajendra rajendra  4096 Jul 19 20:02 .gradle/
-rwxr-xr-x   1 rajendra rajendra  5305 Jul 19 20:02 gradlew*
-rw-r--r--   1 rajendra rajendra  2269 Jul 19 20:02 gradlew.bat
-rw-r--r--   1 rajendra rajendra   360 Jul 19 20:02 settings.gradle
drwxr-xr-x   4 rajendra rajendra  4096 Jul 19 20:02 src/
raj@l23456:~/gradlepractice$ cd src/
raj@l23456:~/gradlepractice/src$ tree
.
├── main
│   ├── java
│   │   └── com
│   │       └── livevox
│   │           └── App.java
│   └── resources
└── test
    ├── java
    │   └── com
    │       └── livevox
    │           └── AppTest.java
    └── resources

10 directories, 2 files

```