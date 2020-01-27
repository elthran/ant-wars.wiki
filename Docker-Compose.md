## Usage:
Add alias for docker compose to .bashrc
- `docker-compose build`
- `docker-compose up -d`
- `docker-compose logs -f`
- `docker-compose stop`

## Others:
- `docker-compose down -v`
- `docker ps`
```
# https://stackoverflow.com/a/42116347
removecontainers() {
    docker stop $(docker ps -aq)
    docker rm $(docker ps -aq)
}

armageddon() {
    removecontainers
    docker network prune -f
    docker rmi -f $(docker images --filter dangling=true -qa)
    docker volume rm $(docker volume ls --filter dangling=true -q)
    docker rmi -f $(docker images -qa)
}
```

## Shortcuts:
- `echo "alias dc='docker-compose'" >> ~/.bashrc`
- `source ~/.bashrc`
This lets you do `dc build`, `dc up -d`, etc.