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
- PostgreSQL 16 Alpine
- Git avec les branches `main`, `dev` et `feat/docs-ux`

## Organisation

- `public/index.html` contient la page visible sur le navigateur.
- `docker-compose.yml` declare le service `web`, le port `8080:80` et le bind mount de `public`.
- `README.md` explique l'installation et le lancement du projet.
- `.env.example` sert de modele sans contenir de secret.
- `.env` doit rester ignore par Git.
- `letterboxd-network` isole les services Docker du reste des reseaux.
- `postgres-data` conserve les donnees PostgreSQL.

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

## HTML5 semantique

- Utiliser les elements HTML5 adaptes : `header`, `nav`, `main`, `section`, `article` et `footer`.
- Donner une structure logique aux titres avec un seul titre principal de niveau `h1`.
- Associer correctement les libelles aux champs de formulaire.
- Eviter les structures uniquement bases sur des elements generiques `div` ou `span` lorsqu'un element semantique existe.

## Accessibilite RGAA AA

- Respecter les exigences RGAA niveau AA lors des futures mises en page.
- Ajouter un texte alternatif pertinent aux images porteuses d'information.
- Conserver des contrastes suffisants entre les textes, les liens et les fonds.
- Ne pas utiliser uniquement la couleur pour transmettre une information.
- Permettre une navigation complete au clavier.
- Conserver des textes lisibles et des informations visibles pour les lecteurs d'ecran.
- Etre attentif aux zones de focus, aux liens explicites et aux messages d'erreur.

## Historique Git

- `main` : branche stable.
- `dev` : branche d'integration.
- `feat/docs-ux` : branche documentaire ou de documentation UX.
- Utiliser des messages Conventional Commits en francais, par exemple `docs: completer le README`.