
## Installation

First off there are some files and directories we need to configure for the system to run properly. From the project root you will need to create a file named `alcove.ini` under `./config`.

Alcove uses Docker to create a container for the system to run, visit https://www.docker.com/products/docker-desktop/ to download docker desktop for whichever OS you are using.

 Once you are in the project directory switch to the docker directory.

```
cd ./docker
```
Now that you are in the docker folder, run the container using 

```
 docker-compose up
```
This will setup the container with minimal effort on the user’s side
