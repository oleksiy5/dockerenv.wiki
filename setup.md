# setup

`virtulabox`, `ubuntu`, `docker`

# container and image

`docker rm -f $(docker ps -a -q)`

`docker rmi $(docker images -a -q)`

`docker pull ubuntu`

`docker images`

`docker run -d ubuntu sleep infinity`

`docker ps`, `docker ps -a`

> docker run mcr.microsoft.com/dotnet/sdk

> 27d6902764a2   mcr.microsoft.com/dotnet/sdk   "sleep infinity" 

`docker exec -it 27d6902764a2 bash`





