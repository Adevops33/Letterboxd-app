# Instructions du projet Letterboxd

## Identite

- Projet : Letterboxd-app
- Auteur : Amine Bouziane
- Depot : Adevops33/Letterboxd-app
- Etat actuel : page d'attente HTML statique servie avec Docker

## Technologies en place

- HTML5 pour la page d'attente
- CSS integre dans `public/index.html`
- Nginx Alpine pour le serveur web
- Docker Compose pour lancer le projet
- Git avec les branches `main`, `dev` et `feat/docs-ux`

## Organisation

- `public/index.html` contient la page visible sur le navigateur.
- `docker-compose.yml` declare le service `web`, le port `8080:80` et le bind mount de `public`.
- `README.md` explique l'installation et le lancement du projet.
- `.env.example` sert de modele sans contenir de secret.
- `.env` doit rester ignore par Git.

## Demarrage

Executer depuis la racine du projet :

```bash
docker compose up -d
```

Ouvrir ensuite `http://localhost:8080`.

## Arret

```bash
docker compose down
```

## Conventions

- Utiliser des noms de fichiers clairs et une indentation coherente.
- Modifier uniquement les fichiers necessaires a la demande.
- Conserver les couleurs, le titre et le contenu personnels deja definis dans la page d'attente.
- Ne pas exposer de secret dans `.env.example`, le README ou les commentaires.
- Ajouter au README toute nouvelle instruction necessaire pour installer ou lancer une fonctionnalite.
- Verifier `docker compose config` apres une modification de `docker-compose.yml`.
- Verifier le rendu HTTP apres une modification de `public`.

## Historique Git

- `main` : branche stable.
- `dev` : branche d'integration.
- `feat/docs-ux` : branche documentaire ou de documentation UX.
- Utiliser des messages Conventional Commits en francais, par exemple `docs: completer le README`.