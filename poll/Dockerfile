# Image de départ : Python 3.11, version alpine (légère)
FROM python:3.11-alpine

# Dossier de travail dans le conteneur
WORKDIR /app

# Copie du code de l'application
COPY . .

# Installation des dépendances (Flask et Redis, lues dans requirements.txt)
RUN pip install --no-cache-dir -r requirements.txt

# Port sur lequel l'application écoute
EXPOSE 80

# Lancement de l'application au démarrage du conteneur
CMD ["flask", "run", "--host=0.0.0.0", "--port=80"]
