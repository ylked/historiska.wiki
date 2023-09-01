[[_TOC_]]

### Clonage du projet

Cloner le projet depuis le lien du [GitLab](https://gitlab-etu.ing.he-arc.ch/isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska), soit en SSH, soit en HTTPS. Depuis un terminal git, se placer dans le répertoire souhaité et entrer la commande suivante avec SSH :

```bash
 git clone git@gitlab-etu.ing.he-arc.ch:isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska.git
```

Ou cette commande avec HTTPS :

```bash
git clone https://gitlab-etu.ing.he-arc.ch/isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska.git
```

### Lancer le projet

Ouvrir l'application Docker Desktop. Ouvrir un terminal pointant sur le répertoire `historiska` et entrer la commande `docker compose up`. Normalement, 4 containers doivent se lancer :

- database
- adminer
- vue-front
- api-server

Une fois tous les containers allumés et fonctionnels, les différents services sont disponibles en localhost sur différents ports :

- Database (MariaDB) : [http://localhost:3306](http://localhost:3306)
- Adminer : [http://localhost:8080](http://localhost:8080)
- Vue-front (Front-end) : [http://localhost:3000](http://localhost:3000)
- Api-server (Back-end) : [http://localhost:8000](http://localhost:8000)

### Première configuration : Laravel

#### Linux & macOS 😄

Un script bash de déploiement local automatique est disponible sous `/data/auto-deployment.sh`. Il suffit de l'exécuter pour démarrer l'application!

#### Windows 😖

La procédure complète de déploiement [se trouve ici](Réalisation/Déploiement sur Windows) 