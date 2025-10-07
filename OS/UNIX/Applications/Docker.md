## Install
- Add Docker's official GPG key:
```
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
- Add the repository to Apt sources:
```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
## Commands
- Compose
```
docker compose up -d
docker compose down
```
- Create volume
```
docker volume create [volume]        
```
- Map host directory to container directory
```
docker run -v [host volume]:[container volume] [container]
```
- List containers
```
docker ps
docker ps -a         // All containers
```
- Remove container
```
docker rm [container-name]
```
- Start/Stop container
```
docker start [container]
docker stop [container]
```
- Prune volumes
```
docker system prune -a --volumes
```
- Execute command within container
```
docker exec [container] [command]
```
- Attach to container shell
```
docker exec -it [container] /bin/sh
```
## Dockerfile
```
// Grab image
FROM [image]

// Grab dependencies
RUN [command]

// Set internal working directory
WORKDIR [path]

// Move from host to working directory
COPY [file] . 

// Set default command when the container starts
CMD ["command", "arguments"]
```
- Build image
```
docker build -t [name] .
```

