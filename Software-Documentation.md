## Overview
Our application has been implemented as rich client Andriod application.
* The Frontend is implemented in Flutter. It communicates with the backend via a RESTful http protocol.
* The backend is a Spring application with a built in h2 database.
* The native application is implemented in c++14. It communicates with the backend via the file system, and the standard in/out.
## Native Gif-Parser
#### Interface
The native giff parser is a commandline application.
* Receives its input CAFF files path
* Creates a gif with the same name to the same location
* Prints the caff-s metadata to the std output.
#### Implementation
The CAFF parser has been implemented in c++14.
* `Main.cpp` contains the main function of the application, it is responsible for the interface
* `ByteReader.h` is a utility class which supports the continuos  processing of large untyped byte arrays.
* `Git.h` supports building GIF files
* `CAFFParser.h` performs the parsing of the CAFF files
* `CIFFdto` and `CAFFdto` represent the metadata contained in the CAFF files
* `JsonUtil` supports the parsing of the two dto classes to Json strings
#### Security
In the implementation we have avoided the usage of traditional `C` pointers and manual memory allocation, memory corruption cannot occurr
## Backend
The backend is implemented as a Spring Application and uses a built in H2 database.
It has two repositories configured
* `AuthUserRepository` stores the user data: passwords and usernames
* `CaffRepository` stores the CAFF files
The businness logic is implemented in two controllers:
* `AuthUserContoller is responsible` for the creation of new users
* `CaffFilesController`  provides an interface for downloading caff files by ID.
The communication with the native application is implemented in the `Parser` class. The caff files and the gifs are provided and collected through the File System. The caffs and gifs are deleted after usage.
#### Security
##### Access controll
The access controll is provided by using Spring security. The Passwords are stored hashed.
 * `quetzalcoatl.caffapplication.config` package contains the security related configurations
 * `quetzalcoatl.caffapplication.base.auth` package contains the role definitions
##### Injection attacks
The repository implementations is safe against SQL-injection attacks
##### CSS
The application is safe against URL  based CSS attacks.
## Frontend
