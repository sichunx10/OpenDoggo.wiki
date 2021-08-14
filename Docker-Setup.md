# Docker Instructions
## Install Docker
Follow instructions [here](https://docs.docker.com/get-docker/) 

## Pull Repo from Dockerhub
Run the following command to download the image:
`docker pull opendoggo/repo-test:latest`

## Local Host 
Run the following command to run the image as a container:
`docker run -it --rm -p 6080:80 <image-name>`

Open browser window and type the following into the address bar:
`127.0.0.1:6080`

## Push to Hub
Commit to local image:
`docker commit <container-name> opendoggo/repo-test:latest`

Push to Hub:
`docker push opendoggo/repo-test:latest`