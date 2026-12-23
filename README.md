# Letterboxd App

## Projet

Letterboxd-app est une première réalisation personnelle autour de l'univers Letterboxd. Cette étape presente une page d'attente programmee en HTML et CSS, puis affichee par un serveur Nginx lance dans Docker.

Auteur : **Amine Bouziane**

## Ce que contient le projet

- Une page d'attente aux couleurs violette et lavande dans `public/index.html`.
- Un titre et un message personnalises par Amine Bouziane.
- Un service web Nginx defini avec Docker Compose.
- Le dossier `public` est partage avec Nginx sans etre modifiable depuis le conteneur.
- Un fichier `.env.example` comme modele pour des variables futures.
- Un fichier `CLAUDE.md` pour documenter les conventions du projet.

## Prerequis

- Docker avec le moteur actif.
- Docker Compose disponible avec la commande `docker compose`.
- Git pour recuperer les sources et gerer les versions.

Sur Windows, Docker Desktop peut fournir Docker et son integration WSL 2. Sur Linux natif, Docker Engine doit etre installe directement sur le systeme.

## Demarrage rapide

1. Ouvrir un terminal a la racine du depot cloné.

   - Sur Windows : utiliser WSL avec Docker Desktop, ou ouvrir un terminal Bash compatible avec Docker.
   - Sur Linux : si vous utilisez deja un terminal Bash ou Linux, aucune installation ou activation de WSL n'est nécessaire.

2. Se placer dans le dossier contenant `docker-compose.yml`.
3. Demarrer le service :

   ```bash
   docker compose up -d
   ```

4. Ouvrir http://localhost:8080 dans le navigateur.

## Architecture Docker

Le fichier `docker-compose.yml` lance un serveur Nginx avec `nginx:alpine` et PostgreSQL avec `postgres:16-alpine`.

- Le site est accessible sur http://localhost:8080.
- Le port `8080` de la machine est relie au port `80` du conteneur.
- Le dossier local `public` est monte en lecture seule dans le dossier web de Nginx.
- Les services `web` et `db` utilisent le reseau interne `letterboxd-network`.
- PostgreSQL conserve ses donnees dans le volume Docker nomme `postgres-data`.
- Les variables PostgreSQL peuvent etre configurees dans un fichier `.env` local.

Avant de lancer PostgreSQL, copier le modele de configuration :

```bash
cp .env.example .env
```

Sur Windows avec PowerShell, utiliser :

```powershell
Copy-Item .env.example .env
```

Modifier ensuite les valeurs du fichier `.env` local. Ne jamais pousser ce fichier sur Git.

## Arreter le service

Depuis la racine du projet :

```bash
docker compose down
```

Cette commande retire le conteneur Compose sans supprimer les fichiers du projet.

## Voir les conteneurs

```bash
docker compose ps
docker compose logs web
```

## Organisation des fichiers

```text
Letterboxd-app/
├── public/
│   └── index.html
├── docker-compose.yml
├── .env.example
├── .gitignore
├── CLAUDE.md
└── README.md
```

## Securite

Le fichier `.env` est ignore par Git.
Le fichier `.env.example` contient uniquement des valeurs factices.