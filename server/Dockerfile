# Utiliser Node LTS Alpine comme image de base
FROM node:lts-alpine

# Définir le répertoire de travail dans le conteneur
WORKDIR /app

# Copier les fichiers package.json et package-lock.json
COPY package*.json ./

# Installer les dépendances
RUN npm install

# Copier le reste des fichiers du serveur
COPY . .

# Exposer le port 9000
EXPOSE 9000

# Définir la variable d'environnement pour MongoDB (sera surchargée dans Docker Compose)
ENV MONGO_URI=mongodb://localhost:27017/mern-db

# Démarrer l'application
CMD ["npm", "start"]
