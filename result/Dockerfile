# Image de départ : Node.js 23, version slim (légère)
FROM node:23-slim

# Dossier de travail dans le conteneur
WORKDIR /app

# Copie du code de l'application (sans node_modules, voir .dockerignore)
COPY . .

# Installation des dépendances (lues dans package.json)
RUN npm install

# Port sur lequel l'application écoute
EXPOSE 80

# Lancement de l'application au démarrage du conteneur
CMD ["npm", "start"]

