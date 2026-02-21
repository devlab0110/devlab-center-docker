FROM node:24

WORKDIR /app

COPY ../../devlab-center-server/package*.json ./
RUN npm install

COPY ../../devlab-center-server .

EXPOSE 5000

CMD ["npm", "run" , "dev"]