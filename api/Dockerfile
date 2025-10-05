FROM node:alpine

WORKDIR /time-app

COPY package*.json /time-app

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "run", "dev"]