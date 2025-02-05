FROM node

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

EXPOSE 3000

ENV MONGODB_IP "172.17.0.2"
ENV MONGODB_PORT "27017"

CMD ["node", "app.js"]