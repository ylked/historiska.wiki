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

#### Configuration automatique

Un script bash (Linux/macOS) de déploiement local automatique est disponible sous `/data/auto-deployment.sh`. Il suffit de l'exécuter pour démarrer l'application. 

#### Configuration manuelle

Lors du premier lancement du serveur d'API, il est nécessaire d'ajouter un fichier `.env` à la racine du dossier `historiska-api-server`. Ce fichier contient toutes les variables et identifiants, qui ne sont pas présents sur le git pour des raisons de sécurité et car le contenu de ce fichier peu varier selon l'environnement dans lequel il se trouve.

##### Fichier `.env` (environnement de développement)

```bash
APP_NAME=Historiska
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=historiska
DB_USERNAME=root
DB_PASSWORD=admin
```

##### Génération de la clé d'application

Ensuite, il est nécessaire de générer une clé d'application. Pour cela, il faut lancer la commande suivante dans un terminal, après avoir démarrer les containers docker :

```bash
docker exec historiska-api-server sh -c "php artisan key:generate"
```

Le message suivant devrait s'afficher :

```plaintext
INFO  Application key set successfully.
```

##### Créer la base de données

Avant d'utiliser l'application, il faut créer la base de données. Laravel est capable de s'en occuper. Pour ceci, il est simplement nécessaire de lancer la commande suivante :

```bash
docker exec historiska-api-server sh -c "php artisan migrate --force"
```

##### Peupler la base de données

Afin que le projet fonctionne correctement, il est bien évidemment nécessaire que la base de données contiennent des cartes à collectionner. Le script python `/data/generate.py` permet de récupérer les données du fichier `/data/personnages.csv` et de les ajouter à la base de données via l'API. Ainsi, il est nécessaire de créer un token d'authentification et **de l'ajouter en tant que variable d'environnement `HISTORISKA_API_KEY`**. Pour rappel, il est possible d'obtenir un token en effectuer une requête sur l'endpoint `/login` de l'API, selon la [documentation](https://gitlab-etu.ing.he-arc.ch/isc/2023-24/niveau-3/3281.1-projet-p3-hes-ete-il/gr-4-historiska/historiska/-/wikis/Conception/Documentation-API-REST).

De plus, il est impératif que l'utilisateur utilisé possède le rôle `admin`. Pour ceci, il est nécessaire de manipuler la base de données _à la main_ et de changer l'attribut `user.is_admin` de 0 vers 1.

La manière la plus simple d'effectuer cette opération est d'utiliser [Adminer](http://localhost:8080) préalablement lancé avec la commande Docker-compose. Les identifiants dans l'environnement de développement sont les suivants :

| champ | valeur |
|-------|--------|
| **System** | MySQL |
| **Server** | db |
| **Username** | root |
| **Password** | admin |
| **Database** | historiska |

###### Commandes à exécuter (Linux)

```bash
# get api key 
curl -X POST -d '{"id": "<username> or <email>", "password":"<password>"}' http://localhost:8000/api/login

# set env var with api key 
export HISTORISKA_API_KEY=<your api key>

# run script
python3 generate.py
```