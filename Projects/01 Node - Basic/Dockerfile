# base image
FROM node

WORKDIR /app

COPY package.json /app/

RUN npm install

# First . - folder to copy to docker image
# Second . - Destination of the copied file inside the image
COPY . /app/


# Port 80 is exposed to the local system (purely for documentation - can be removed with no effect)
EXPOSE 80

# previous commands -> seting the container image
# next commands     -> run the application 

CMD [ "node", "server.js" ] 
