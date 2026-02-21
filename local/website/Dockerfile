FROM node:24

WORKDIR /app

COPY ../../devlab-center-website/package*.json ./
RUN npm install

COPY ../../devlab-center-website .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host"]