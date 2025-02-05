## Containers
    Applications + Environment to run the Applications
    You runa container based on an image

## Links
* [Install on Windows](https://docs.docker.com/desktop/install/windows-install/)
* [Docker Toolbox](https://github.com/docker-archive/toolbox/blob/master/docs/toolbox_install_windows.md): for PCs that don't match the requirements (e.g. Hyper-V)
* [Install on Linux]()


# Commands
## Manage Containers

1. `docker ps -a`: List all containers (running or not)
1. `docker rm [container name]`: delete container 
1. `docker ps`: List running containers
1. `docker images`: List of all images
1. `docker image prune --all --force`: delete all images (only the ones not associated to containers)

## Run docker container
* `docker run node`: Create and run a new container from an image. If not local, imports from docker hub
* `docker run -it node`: executa o container expondo no terminal
* `docker run -p 3000:80 sha256:9188ba1473e79f2aadb8742e4a6c020a5327ed7626b1a585b61527825c27d0aa`: run a docker and expose an internal port (port: 80) to the command to the local system (port: 3000)
* `docker run --name mycontainer --rm myimage`: create a container and assigns a name
* `docker run --name node-data-app -d -p 3000:80 --rm -v feedback:/app/feedback node-data:volumes`: run a docker container and creates a named volume (that can be reused)
* `docker run --name node-data-app -d --rm -p 3000:2000 --env PORT=2000`: Run container with environment variable (`PORT`)


### Start/Stop containers
* `docker start [Container id - e.g. 9b63dd08a67f]`: to run a container 
* `docker stop [Container id - e.g. 9b63dd08a67f]`: to stop a running container
* `docker logs [container name]`: see past logs from one container
* `docker logs -f trusting_darwin`: see past and future logs from one container
* `docker attach [container name]`: attach to a container that is running on detached mode

### Information about container
* `docker container inspect [container name]` 

## Build images
* `docker build [Dockerfile path]`: build docker container based on the instructions of the Dockerfile
* `docker build -t myimage:latest [Dockerfile path]`: build docker image and assign a name
* `docker build -t volumes:dev --build-arg DEFAULT_PORT=8000 [Dockerfile path]`: build image with an argument (`DEFAULT_PORT=8000`). Inside the dockerfile it must be declared (e.g. `ARG DEFAUT_PORT=80`) and can be used for other commands (e.g. `$DEFAUT_PORT`)

## Build networks
* `docker network create [network-name]`


## General
1. Docker instances can make external (http) request without any change
1. Use `host.docker.internal` to refer to host machine localhost. E.g. `mongodb://host.docker.internal:27017/swfavorites` 

## Docker compose
### Relevance
* Building/Running containers from command line is troublesome
* Difficult to orchestrate when we have multiple containers
* Not necessary to use the full path for folders and files

### Commands
* `docker-compose up -d`: download/build images and run containers in detached mode
* `docker-compose down`: take down container
* `docker-compose build`: build images without running them 
* `docker-compose up -d --build [service name (optional)]`: force rebuild images 

## 06 Utility Containers
Make software's available without installing them:
* `docker run -it -d  node`: run a container (`node`) allowing interaction (`it`) and in detached mode
* `docker exec -it hopeful_hopper npm init`: run a container and execute a command in it
* `docker run -it -v "C:\Users\felip\OneDrive\Documentos\Cursos Online\Docker and Kubernetes\Projects\06 Utility Container:/app" mynpm init`: run a container (`mynpm`) using a bind volume in the current folder
* `docker-compose run -rm npm init`: use docker compose to run commands to make commands smaller. 

# Kubernetes
## Preparation
* Install [kubectl ](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/#verify-kubectl-configuration)
* Install [minikube](https://minikube.sigs.k8s.io/docs/start/)

## Starting environment
* `minikube start --driver=virtualbox --no-vtx-check`: initialize without checking if virtualization is enable in BIOS (it is ON, but didn't work without bypassing the checks)

* `docker context use default`: if `minikube status` returns the warning `Unable to resolve the current Docker CLI context "default"`

## Health check
* `minikube status`: check if all services are running

## Control a **POD**
### Imperative
* `kubectl create deployment [deployment name] --image=[image name]`: IMPORTANT! The docker image needs to im docker hub or similar
* `kubectl expose deployment first-app --type=LoadBalancer --port=8080`: expose the port 8080 using load balancer
* `kubectl scale deployment/[name of the pod] --replicas=[number of replicas]`
* `kubectl set image deployment/[name of the pod] [old image name]=[path to dockerhub new image]`: Get a new docker image for containers running in a pod. Necessary to have a different TAG for the container image build, so kubernete understands that it is necessary to update

### Declarative
* `kubectl apply -f .\deployment.yaml `

## Status
* `kubectl get pods`: Status of the pods
* `minikube dashboard` 
* `kubectl get services`: running service
* `kubectl rollout status deployment/[name of the pod]`: get the status of the pod container images update
* `kubectl get pv`: persistent volume
* `kubectl get pvc`: persistent volumes CLAIM
* `kubectl get configmap`: environment variables listed in a file
* `kubectl get namespaces`

## Deleting
### Imperative
* `kubectl delete deployment first-app`: deployment
* `kubectl delete service first-app`: service

### Declarative
* `kubectl delete -f .\service.yaml`
