# Network and Communication

## Basic Command
`docker run --name favorites --rm -p 3000:3000 favorites-node`
`docker run -d --name mongodb mongo`

# Connecting containers in a single network
* `docker network create favorites-net`: creates a network called `favorites-net`
* Put containers in the same network (`--network favorites-net`)
    * `docker run --name favorites --rm -p 2000:3000 --network favorites-net favorites:dockernet`
    * `docker run -d --name mongodb --network favorites-net mongo`
    Important: docker will automatically link requests to other containers if they have the requisition has the container name. Ex: `mongodb:27017/swfavorites` => mongodb is a container name
