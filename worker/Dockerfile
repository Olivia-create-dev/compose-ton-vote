# Étape 1 (builder) : image Maven pour compiler le projet Java
FROM maven:3.9.9-eclipse-temurin-24-alpine AS builder

# Dossier de travail de la compilation
WORKDIR /code

# Copie de la liste des dépendances, puis téléchargement des dépendances
COPY pom.xml .
RUN mvn dependency:resolve

# Copie du code source, puis compilation et création du .jar
COPY src ./src
RUN mvn package

# Étape 2 : image légère, seulement de quoi lancer du Java
FROM eclipse-temurin:24-jre-alpine

# Dossier de travail du programme
WORKDIR /app

# Copie du .jar compilé depuis l'étape builder
COPY --from=builder /code/target/worker-jar-with-dependencies.jar .

# Lancement du worker au démarrage du conteneur
CMD ["java", "-jar", "worker-jar-with-dependencies.jar"]
