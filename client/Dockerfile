# Étape 1 : Utiliser Node LTS Alpine pour build
FROM node:lts-alpine AS build

# Définir le répertoire de travail
WORKDIR /app

# Copier les fichiers package.json et package-lock.json
COPY package*.json ./

# Installer les dépendances
RUN npm install

# Copier le reste des fichiers du client
COPY . .

# Construire l'application React
RUN npm run build

# Étape 2 : Installer un serveur HTTP léger pour servir le build
FROM node:lts-alpine

# Installer 'serve' globalement
RUN npm install -g serve

# Copier le build de l'étape précédente
COPY --from=build /app/build /app/build

# Définir le répertoire de travail pour le serveur
WORKDIR /app

# Exposer le port 3000
EXPOSE 3000

# Démarrer le serveur pour servir le build React
CMD ["serve", "-s", "build", "-l", "3000"]
