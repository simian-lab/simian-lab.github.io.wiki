# Instalation
- For ubuntu: [Here](https://docs.docker.com/engine/installation/ubuntulinux/)
- For Mac: [Here](https://docs.docker.com/mac/step_one/)
- For Windows: [Here](https://docs.docker.com/engine/installation/windows/)

# Useful commands
- Show all the import/download docker images `docker images`
- Show all the running containers `docker ps`
- show all the containers `docker ps -a`
- Pull a new image from dockerhub `docker pull Author/imageName:version` example `docker pull ubuntu:12.04`
- Stop a container `docker stop #idcontainer`
- Delete a container `docker rm #idcontainer`
- Delete an image `docker rmi #idimage/#nameimage:version`
- Run a single docker container without vagrant `docker run -i -t --name=NombreContainer ubuntu:13.10 /bin/bash` in this case, you'll execute the "/bin/bash" command inside the "ubuntu:13.10" machine called "NombreContainer"
- Commit or save a new local docker image from a container `docker commit -m "Some information" -a "Author Information" #idContainer OptionalAuthor/ImageName:OptionalVersion` *Example1*: `docker commit -m "Apache install" -a "Author@mail.com" af224Fdsht662 ubuntu-apache` *Example2:* `docker commit -m "Apache install" -a "Author@mail.com" af224Fdsht662 author/ubuntu-apache:v1`
- After made the commit, you must to push it, run the command `docker push [Name of the image commited]` *Example:* `docker push author/ubuntu-apache:v1` now the repo should appear on the [Docker Repositories](https://hub.docker.com/)
- Save a local docker image as a file `docker save Full/NameOfImage > /home/LocalImage.tar`
- Load a docker image file `docker load < /home/LocalImage.tar` similar to a "docker pull"
- Rename a image `docker tag #id NewNameOfImage` you'll keep 2 images with the same id but diferent name, so you should run the command `docker rmi #OldNameOfImage` to delete the old tag
- Stop all the docker containers `docker stop $(docker ps -a -q)`
- Delete all the docker containers `docker rm $(docker ps -a -q)`

# Vagrant+Docker
- Download the ubuntu:15.04 preconfigured docker image from [drive](https://drive.google.com/open?id=0B8Ik8985ahOwYUY0UXMtSWRxT0E)
- Set a folder for your new project and paste the Vagrantfile and the /dev/ folder from this [repo](https://github.com/simian-lab/DockerBasicImage)
- Import the custom image `docker load < /folder/downloads/ImagenSimian.tar`
- Consult the id of the new image `docker images`
- Rename the image `docker tag #imageid simian/ubuntulamp:latest`
- Delete the old tag `docker rmi zheiran/lampubuntu:v1`
- From bash in the folder of the proyect `vagrant up`
- The subfolder /dev/InitialUbuntu it's an option in case you dont have the simian custom docker image, just replace the content of /dev/docker with it and `vagrant up` from the console

# Mac troubleshooting
Make sure you're running the latest version of Vagrant, it'll save you some headaches.

Running vagrant+docker in Mac is a bit more complicated than in Linux. At one point it'll ask for a password, which should be `tcuser` (don't ask us why).

# Useful links
- Save and export [guide](http://tuhrig.de/difference-between-save-and-export-in-docker/)