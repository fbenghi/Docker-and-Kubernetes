# command to create all necessary volumes

`docker run --name node-data-app -d --rm -p 3000:80  -v feedback:/app/feedback -v "C:\Users\felip\OneDrive\Documentos\Cursos Online\Docker and Kubernetes\Projects\03 Node - Handling Data\data-volumes-01-starting-setup:/app:ro" -v /app/temp -v /app/node_modules volumes:nodemon`

Explaining:
* `docker run`: creates/run a container 
* `--name node-data-app` 
* `-d`: detach (doesn't block the terminar) 
* `--rm`: Remove the container after execution
* `-p 3000:80`: external port 3000 to [container] internal port 80  
* `-v feedback:/app/feedback`: creates named volume called "feedback" 
* `-v "C:\Users\felip\OneDrive\Documentos\Cursos Online\Docker and Kubernetes\Projects\03 Node - Handling Data\data-volumes-01-starting-setup:/app:ro"`: creates Bind Mount for app folder (inside the container) and binds it to external folder,and guarantees that the volume is READ ONLY (ro)
* `-v /app/temp`: volumes are per default read/write, but by making app folder read-only (`:ro`) all subfolders became read-only also. So app/temp was converted to a volume, so server.js could write to it
* `-v /app/node_modules`: creates an anonymous volume inside the container, so it doesn't get overwritten by the previous command. Equivalent to `VOLUME [ "/app/feedback" ]` inside the docker file
* `node-data:volumes`: indicates the image to be used

Important: the automatic update of the server.js file doesn't work because I'm using Power Shell 2. To solve it, refer to `windows-wsl2-file-events`

# Configuring ENV variables

## Using command line
`docker run --name node-data-app -d --rm -p 3000:2000 --env PORT=2000 -v feedback:/app/feedback -v "C:\Users\felip\OneDrive\Documentos\Cursos Online\Docker and Kubernetes\Projects\03 Node - Handling Data\data-volumes-01-starting-setup:/app" -v /app/temp -v /app/node_modules volumes:env`

Explaining:
* `--env PORT=2000`: configures environment variable `PORT` to 2000. 


## Using file
`docker run --name node-data-app -d --rm -p 3000:2000 --env-file ./.env -v feedback:/app/feedback -v "C:\Users\felip\OneDrive\Documentos\Cursos Online\Docker and Kubernetes\Projects\03 Node - Handling Data\data-volumes-01-starting-setup:/app" -v /app/temp -v /app/node_modules volumes:env`

Explaining:
* `--env-file ./.env`: configures environment from file .env