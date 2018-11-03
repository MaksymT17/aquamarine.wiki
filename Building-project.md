## How to build project

Project building process based on [Cmake](https://en.wikipedia.org/wiki/CMake). Required C++ compiler, required C++14 standard.
On current stage result of build will be executable file with sample of comparison. Executable file will be created regarding to platform at which it was started.For building added script 'build.sh', which start building procedures under linux environment. 

Result of execution script will be stored in 'build/' folder. In case if needed rebuild and start executable file there was added 'run.sh' - it will remove existing build files and start whole procedures again and if compilation/linking will be successfull will be launched executable file, in console output will be visible information about opening files, analyzing etc. During execution will be created log file with general information and timestamps - which can be also used for understanding waht was done recently with executable. 

Build also possible for Android platform, all what needed - Android Ndk, after setting proper ndk-build environment and existing project make files it can be done. It was not tested, as Android platform is not a main focus. 

## How to build unit tests
Unit tests created as separate subproject which use required sources from Aquamarine sources defined in separate cmake file. As for main project for linux platform was added script for building and execution of UTs. 

Result of this execution will be shown in output console, if at least 1 test will fail - whole test fails. Execution of this script is required before delivering any commit to master branch. Minimal coverage for Aquamarine project is 80%.
