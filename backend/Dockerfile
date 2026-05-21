FROM node:16-alpine

WORKDIR /app

COPY package*.json ./

# On installe les dépendances (express et mysql2).
RUN npm install

COPY . .

EXPOSE 3000

# La commande d'allumage quand le conteneur démarre.
CMD ["node", "server.js"]