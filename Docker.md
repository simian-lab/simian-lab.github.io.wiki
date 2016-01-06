# Instalation
- For ubuntu: [Here](https://docs.docker.com/engine/installation/ubuntulinux/)
- For Mac: [Here](https://docs.docker.com/mac/step_one/)
- For Windows: [Here](https://docs.docker.com/engine/installation/windows/)

# Usefull commands
- Show all the import/download docker images `docker images`
- Show all the running containers `docker ps`
- show all the containers `docker ps -a`
- Pull a new image from dockerhub `docker pull Author/imageName:version` example `docker pull ubuntu:12.04`
- Stop a container `docker stop #idcontainer`
- Delete a container `docker rm #idcontainer`
- Delete an image `docker rmi #idimage/#nameimage:version`
- Stop all the docker containers `docker stop $(docker ps -a -q)`
- Delete all the docker containers `docker rm $(docker ps -a -q)`