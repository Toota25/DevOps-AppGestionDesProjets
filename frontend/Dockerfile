# Image du frontend Angular (build multi-etapes)

# Etape 1 : construire l'application Angular avec Node
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npx ng build --configuration production

# Etape 2 : servir les fichiers statiques avec Nginx (image tres legere)
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist/frontend/browser /usr/share/nginx/html
EXPOSE 80
