# Image du backend Spring Boot
# Image de base legere (Alpine) avec seulement le JRE 21
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Copier le livrable genere par Maven (mvn package) dans target/
COPY target/*.jar app.jar

# Port de l'API Spring Boot
EXPOSE 8080

# Lancement de l'application
ENTRYPOINT ["java", "-jar", "app.jar"]
