# Compose ton vote

Application de vote multi-conteneurs orchestrée avec Docker Compose : les visiteurs votent pour leur école préférée et suivent les résultats en temps réel.

## Objectif

Mettre en pratique la conteneurisation d'une application composée de plusieurs services écrits dans des langages différents :

- écrire un Dockerfile pour chaque service applicatif (Python, Node.js, Java), dont un build multi-stage pour le worker Java ;
- orchestrer les 5 services avec Docker Compose ;
- isoler les services dans des réseaux séparés et conserver les votes dans un volume.

| Service | Rôle | Technologie | Port |
|---|---|---|---|
| `poll` | Page de vote | Python, Flask | 5000 |
| `redis` | File d'attente des votes | Redis 7 | 6379 |
| `worker` | Lit les votes dans Redis et les enregistre dans la base | Java, Maven | |
| `db` | Base de données des votes | PostgreSQL 16 | 5432 |
| `result` | Page des résultats en temps réel | Node.js, Socket.IO | 5001 |

Les services communiquent à travers 3 réseaux bridge :

- `poll-network` : `poll` et `redis` ;
- `worker-network` : `redis`, `worker` et `db` ;
- `result-network` : `db` et `result`.

Ainsi, la page de vote n'a jamais accès directement à la base de données. Les votes sont conservés dans le volume `db-data`, et la table `votes` est créée au premier démarrage à partir du fichier `schema.sql`.

## Prérequis / Configuration

- Docker et Docker Compose installés (Docker Desktop sous Windows ou macOS).
- Les ports 5000, 5001, 5432 et 6379 doivent être libres sur la machine.
- Les identifiants PostgreSQL sont définis dans `docker-compose.yml` (`postgres` / `postgres`). Ils servent uniquement à l'environnement local de démonstration.

## Installation

1. Cloner le dépôt :

```bash
git clone https://github.com/Olivia-create-dev/compose-ton-vote.git
cd compose-ton-vote
```

2. Construire les images et lancer les 5 services :

```bash
docker compose up --build
```

3. Ouvrir l'application dans le navigateur :

- vote : http://localhost:5000
- résultats : http://localhost:5001

4. Arrêter les services :

```bash
docker compose down
```

Pour effacer aussi les votes enregistrés, ajouter l'option `-v`, qui supprime le volume `db-data` :

```bash
docker compose down -v
```

## Auteur

Olivia TOSSOU
