# UNDER CONSTRUCTION

# Introduction
Container is a software packaging method that allows the software to run on various OS. Yandasoft is built and packaged using Docker, and can be downloaded from DockerHub.

# Docker
Steps
The steps in this manual have been tested on the following host systems running on personal machines (ie. non HPC):

* Linux (Ubuntu18.04)
* MacOS 10.15 "Catalina"
* Windows 10

It should work from other platforms that can run docker.

## Step 1. Install docker
This step is necessary only if you have not installed docker in your computer.

### Step 1.1. Basic installation
The centrepiece of this virtualisation method. An overview can be found here: https://docs.docker.com/install/overview/. Procedure for a particular platform can be found in the sub-directories. Installation instruction for specific OS can be found here: 
* Ubuntu: https://docs.docker.com/install/linux/docker-ce/ubuntu/
* Mac: https://docs.docker.com/docker-for-mac/install/
* Windows: https://docs.docker.com/v17.09/docker-for-windows/install/

### Step 1.2. Avoiding sudo (Linux only)
To avoid using sudo all the time, we need to add docker group if it does not already exist, and then add the current user to the group.
```
sudo groupadd docker
sudo gpasswd -a $USER docker
newgrp docker
```

## Step 2. Run Yandasoft docker container
Note that docker will first automatically download the image, which in turn will be run as container inside your system. You will run Yandasoft from inside that container.

### Step 2.1. Make local yandasoft directory
For convenience, make local directory for yandasoft. Later, this directory will be linked to the container, so that executables inside the container can "see" files in this directory.
```
mkdir yandasoft
```

### Step 2.2. Pull pre-built docker image from DockerHub
A pre-built image is already stored in DockerHub. Simply pull this image to our computer using this command:
```
docker pull csirocass/yandasoft:release
```
The image will be now pulled to our computer. This takes a while, but it's still faster than building everything from scratch. When it's finished, we can see that the image now resides locally by typing this:
```
docker images
The output will be something like this:

REPOSITORY           TAG      IMAGE ID      CREATED     SIZE
...
csirocass/yandasoft  release  3ea2ce3f5de4  4 days ago  1.33GB
...
```

### Step 2.3. Make docker container based on the image
We want interactive docker session for the container (hence "-it" directive). To be able to access files in the host file system from within the container, we do bind-mounting using the "-v" directive, which maps host directory to container directory. So to map "/my_path/yandasoft" (replace this with your path) in the host to "/home" in the container, do the following.
```
docker run -it -v /my_path/yandasoft:/home csirocass/yandasoft:release /bin/bash
```
This command will create docker container based on the image mentioned above, and we will be taken into the docker environment (in this case it's Linux). A bash session from the container will replace our current local session. The meaning of the command options "-it v" is explained below.
```
--interactive , -i  Keep STDIN open even if not attached
--tty         , -t  Allocate a pseudo-TTY
--volume      , -v  Bind mount a volume
```
Note that the options "-i" and "-t" are usually used together, because an interactive session works better with TTY, so they are abbreviated as "-it".

## Step 3. Execute Yandasoft commands
Simply go to home directory, and run ASKAP commands. Shown in the example below is running "cimager" using configuration file "config.in". Note that the file needs to be supplied separately from within the host file system.
```
cd /home
cimager -c config.in
```
To explore available commands, take a look in this directory:
```
ls /usr/local/bin
```

## Step 4. Shut down and clean up
To end the session, simply type:
```
exit
```
This will take us out of docker environment and back to the host OS. Note that after we exit the session, the container is no longer running, but it still exists. To list all the containers (including those that are no longer running), execute this:
```
docker ps -a
```
This will give output that looks like this:
```
CONTAINER ID  IMAGE                        COMMAND      CREATED       STATUS                      PORTS  NAMES
...
5d13369bb11f  csirocass/yandasoft:release  "/bin/bash"  27 hours ago  Exited (127) 33 seconds ago        romantic_spence
...
```
After running (and exiting) docker for a number of times, we might end up with too many containers. For ease of management, we can remove the containers using the following command (replace "container_id" with appropriate number):
```
docker rm container_id
```
Similarly, after a while we might end up with too many images. This is how to remove an image:
```
docker rmi image_id
```
Note that if the image has dependent child image, it will not be deleted. All of its child images must be deleted first.

## More on Docker
### Restarting container
When we exit a container, it's still available for future use, until we explicitly delete it. We can restart and stop a container by typing this commands:
```
docker restart container_id
docker stop container_id
```
However, a container restarted this way will run in the background. For our purpose, we would like to have an interactive session, and the command for that is as follows:
```
docker exec -it container_id /bin/bash
```
where the options have the same meaning as in the "docker run" command that we used before.
```
--interactive , -i  Keep STDIN open even if not attached
--tty         , -t  Allocate a pseudo-TTY
```
Note that the directory that was mounted at the beginning (by "docker run" command) is still mounted, so there is no need to repeat the mounting process.

# Singularity
TODO: Add info ...