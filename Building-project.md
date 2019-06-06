## How to build project

Project building process based on [Cmake](https://en.wikipedia.org/wiki/CMake). Required C++ compiler with C++14 standard.
On current stage result of build will be executable file with sample of comparison. After compilation and linking will be created executable file, as project based on CMakeLists file, it can easily imported by IDE under Linux/Windows. 

### Linux builds
For building added bash-script 'build.sh', which start building procedures under linux environment. After build complete executable can be launched via 'run.sh' where in console output will be printed result of comparison, other information can be found at log file. Script - 'rebuild_start.sh' will do as both 'build.sh' & 'run.sh'. Result of script execution will be stored in 'build/' folder. During execution will be created log file with general information and timestamps - which can be also used for understanding waht was done recently with executable. 

Build also possible for Android platform. But to make it as real solution - can be used as library C++ or ported to Java, then custom Android application can use this functionality for calculations based on images provided by built in camera or other connected devices. it has not been tested.

## How to build unit tests
Unit tests created as separate subproject which use required sources from Aquamarine sources defined in separate cmake file. As for main project for linux platform was added script for building and execution of UTs. 

Result of this execution will be shown in output console, if at least 1 test will fail - whole test fails. Execution of this script is required before delivering any commit to master branch. Minimal coverage for Aquamarine project is 80%.
