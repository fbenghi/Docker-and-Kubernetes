FROM node:14

ARG DEFAUT_PORT=80

WORKDIR /app

COPY package.json .

RUN npm install

COPY . /app/

ENV PORT $DEFAUT_PORT

EXPOSE $PORT

#VOLUME [ "/app/feedback" ]

CMD [ "npm", "start" ]