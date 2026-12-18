# TP Docker — WordPress & MySQL 


## Niveau 1 — Novice (WordPress + MySQL en CLI)

### 1. J'ai commencer par crée de volumes reseau 

<img src="screenshots/NV1/n1-01-volume-reseau-et-premier-run-err-port8080.png" alt="Création des volumes et du réseau">

- `docker volume create` crée un espace de stockage géré par docker afin de ne pas perdre les données si le conteneur est supprimé
- `docker network create app` crée un réseau privé pour que les conteneurs puissent se parler directement par leur nom sans avoir besoin connaître leur adresse IP

### 2. Lancer MySQL et WordPress (port 3000)

<img src="screenshots/NV1/n1-02-run-mysql-wordpress-et-ps.png" alt="Lancement de MySQL, WordPress et vérification docker ps">

Explication des options utilisées dans mes deux commandes `docker run` :
- `docker run` : crée et démarre un conteneur à partir d'une image
- `-d` : lance le conteneur en arrière-plan
- `--name` : donne un nom simple au conteneur 
- `--network app` : connecte les deux conteneurs sur le même réseau 
- `-e` : passe les variables d'environnement (nom , utilisateur, mot de passe,etc..)
- `-v` : relie mon volume nommé au dossier interne du conteneur
- `-p 3000:80` : relie le port `80` du conteneur WordPress au port `3000` de ma machine
- `docker ps` : liste les conteneurs en cours d'exécution pour vérifier qu'ils sont bien `Up`.

### 3. Installer WordPress et créer un article

J'ai ouvert `http://localhost:3000`, fait l'installation de WordPress et publié un article 

<img src="screenshots/NV1/n1-03-article-wordpress-avant-suppression.png" alt="Article WordPress créé">

### 4. Tester la persistance des données

<img src="screenshots/NV1/n1-04-stop-et-rm-conteneurs.png" alt="Arrêt et suppression des conteneurs">

- `docker stop web db` arrête les deux conteneurs.
- `docker rm web db` les supprime complètement.

Pendant l'arrêt localhost n'est plus accessible donc le conteneur est bien coupé :

<img src="screenshots/NV1/n1-06-site-inaccessible-pendant-arret.png" alt="Site inaccessible pendant l'arrêt">

J'ai ensuite relancé les deux conteneurs en rattachant les mêmes volumes `dbdata` et `wordpress` :

<img src="screenshots/NV1/n1-05-relance-conteneurs-persistance.png" alt="Relance des conteneurs">

En rechargeant localhost, mon article **« cour docker »** est toujours là, les conteneurs ont été supprimer et recréés, mais les volumes ont tout sauvegarder

<img src="screenshots/NV1/n1-07-article-wordpress-apres-relance.png" alt="Article toujours présent après relance">

## Niveau 2 — Engineer

### 1. Sortir les mots de passe dans un `.env`

J'ai mis toutes mes variables dans un fichier `.env` local pour ne plus écrire les mots de passe dans mes commandes :
**`.gitignore`** contient `.env` pour éviter de pousser mes mots de passe sur GitHub
**`.dockerignore`** contient `.env` et `.git` pour éviter que Docker les copie dans l'image
**`.env.example`** documente les variables attendues sans les vrais mots de passe pour une question de sécurité 

<img src="screenshots/NV2/n2-02-gitignore.png" alt="Contenu de .gitignore">

<img src="screenshots/NV2/n2-03-dockerignore.png" alt="Contenu de .dockerignore">

<img src="screenshots/NV2/n2-04-env-example.png" alt="Contenu de .env.example">

<img src="screenshots/NV2/n2-06-fichiers-projet-ls.png" alt="Vérification des fichiers créés">

### 2. Créer le `Dockerfile` et builder l'image

<img src="screenshots/NV2/n2-05-dockerfile-healthcheck.png" alt="Contenu du Dockerfile">

`FROM wordpress:6.7` : c'est l'image officiel de wordpress
`HEALTHCHECK` : docker teste toutes les 30s si wordpress répond avec `curl` sans réponse en 5s après 30s de démarrage et 3 échecs le conteneur passe en `unhealthy`
- `EXPOSE 80` : c'est le port interne utilisé par le conteneur

<img src="screenshots/NV2/n2-07-docker-build-et-images.png" alt="Build de l'image et docker images">

`docker build -t tp_docker_fils:1.0 .` construit l'image à partir du `Dockerfile` du dossier courant et lui donne le nom et le tag `tp_docker_fils:1.0`
`docker images` confirme que l'image a bien été créée

### 3. Relancer avec `.env`, restart policy et limite à 512 Mo

<img src="screenshots/NV2/n2-08-run-mysql-env-restart.png" alt="Relance de MySQL avec --env-file et --restart">

<img src="screenshots/NV2/n2-09-run-wordpress-512m-custom.png" alt="Relance de WordPress avec 512 Mo et image custom">

- `--env-file .env` : charge les variables depuis le fichier `.env` pour eviter de taper dans la commande.
- `--restart unless-stopped` : relance automatiquement le conteneur s'il plante ou si la machine redémarre sauf pour un arrêt manuel
- `--memory=512m` : empêche wordpress d'utiliser plus de 512 mo de ram
- `tp_docker_fils:1.0` : utilise mon image personnalisée avec le health check.

### 4. Vérifier le statut, la RAM et le réseau

<img src="screenshots/NV2/n2-10-healthy-stats-512m-et-network-inspect.png" alt="Vérification healthy, limite 512 Mo et inspection du réseau">

- `docker ps` : affiche bien `(healthy)` sur `web`, ce qui valide le health check
- `docker stats --no-stream` : affiche la consommation instantanée et confirme la limite à `512MiB`
- `docker network inspect app` : montre les détails du réseau `app`  et les IP internes attribuées aux conteneurs

## Niveau 3 — Architect (Docker Compose + phpMyAdmin)

### 1. Décrire toute la stack dans `docker-compose.yml`

<img src="screenshots/NV3/n3-01-docker-compose-yml.png" alt="Fichier docker-compose.yml">

- **`db`** : aucune section `ports:` donc MYSQL n'est pas exposé sur la machine hôte, seuls `web` et `phpmyadmin` peuvent lui parler sur le réseau `app`
- **`web`** : `build: .` reconstruit mon `Dockerfile`, `mem_limit: 512m` garde la limite mémoire et `depends_on: db` démarre la base en premier
- **`phpmyadmin`** : ouvert sur le port `8081`, et `PMA_HOST: db` lui indique de se connecter au conteneur `db`.

### 2. Lancer et vérifier la stack

<img src="screenshots/NV3/n3-02-docker-compose-up.png" alt="Lancement avec docker compose up">

<img src="screenshots/NV3/n3-03-docker-compose-ps-healthy.png" alt="Statut des services avec docker compose ps">

- `docker compose up -d --build` construit l'image wordpress crée le réseau et les volumes, et lance les 3 services en une seule commande
- `docker compose ps` montre les 3 conteneurs actifs : `web`, `phpmyadmin`, et `db`

wordpress répond bien sur `http://localhost:3000`, et phpMyAdmin sur `http://localhost:8081` se connecte au serveur `db` pour afficher la base `wordpress` :

<img src="screenshots/NV3/n3-05-wordpress-compose-3000.png" alt="WordPress sur le port 3000">

<img src="screenshots/NV3/n3-04-phpmyadmin-login-8081.png" alt="Page de connexion phpMyAdmin">

<img src="screenshots/NV3/n3-06-phpmyadmin-connecte-db.png" alt="phpMyAdmin connecté à db">

### 3. Arrêter la stack

La commande `docker compose down` permet d'arrêter et de supprimer proprement les 3 conteneurs et le réseau créé par compose, tout en gardant les volumes intacts

## Problèmes rencontrés et solutions

| # | Étape | Problème | Pourquoi | Solution |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Niveau 1 | Volume avec un long nom (`ec08...`) et erreur `unknown command` à la suppression | J'ai tapé `docker volume create` sans nom, puis inversé l'ordre (`docker <id> rm`) | Supprimé avec `docker volume rm <id>` puis recréé avec `docker volume create dbdata` |
| 2 | Niveau 1 | Oubli des `-v` et port `8080` au lieu de `3000` | J'avais repris l'exemple du cours sans l'adapter à la consigne du TP | Arrêt/suppression des conteneurs et relance avec `-v` et `-p 3000:80` |
| 3 | Niveau 1 | `docker run web` → `pull access denied` | `docker run` cherche une image sur Docker Hub, pas un ancien conteneur supprimé | Relance des commandes complètes avec les vraies images (`mysql:8.4` et `wordpress`) |
| 4 | Niveau 1 | `>docker run` → `Command 'run' not found` | J'avais un `>` collé devant `docker`, donc le terminal a pris `run` pour la commande | Relancé sans le `>` devant `docker` |
| 5 | Git / WSL | `git init` → `chmod failed: Operation not permitted` | J'étais dans `/mnt/c/...` (disque Windows), où Linux ne peut pas changer les permissions | Copié le projet dans `~/tp-docker` (dossier Linux) puis refait `git init` |
| 6 | Git / GitHub | `Author identity unknown`, `orgine` et mot de passe refusé au `push` | Identité Git pas encore réglée, faute de frappe sur `origin`, et GitHub n'accepte plus le mot de passe en HTTPS | Configuré `user.name`/`user.email`, renommé `orgine` en `origin`, et utilisé un Personal Access Token |

### Détail des erreurs en images

#### Erreur 1 — Volume anonyme et mauvaise syntaxe de `rm`
- **Problème :** Un volume anonyme `ec08f252...` a été créé, puis `docker ec08... rm` a échoué.
- **Pourquoi :** Sans nom après `docker volume create` docker à génère un ID aléatoire
- **Correction :** `docker volume rm ec08...` puis `docker volume create dbdata`.

<img src="screenshots/NV1/n1-err-01-volume-anonyme-et-rm.png" alt="Erreur volume anonyme et rm">

#### Erreur 2 — `docker run web` après `docker rm`
- **Problème :** `pull access denied for web, repository does not exist`.
- **Pourquoi :** Une fois supprimé avec `docker rm` le conteneur n'existe plus `docker run` attend le nom d'une **image**, pas d'un conteneur.
- **Correction :** j'ai relancer les deux commandes `docker run` complètes avec `mysql:8.4` et `wordpress`.

<img src="screenshots/NV1/n1-err-02-docker-run-web-pull-denied.png" alt="Erreur docker run web">

#### Erreur 3 — Chevron `>` devant `docker`
- **Problème :** `Command 'run' not found`.
- **Pourquoi :** `>docker` crée un fichier vide nommé `docker` en bash, donc le terminal a essayé de lancer `run`.
- **Correction :** Relancer la commande sans le `>`.

<img src="screenshots/NV1/n1-err-03-chevron-devant-docker.png" alt="Erreur chevron devant docker">

#### Erreur 4 — `git init` bloqué dans `/mnt/c/` sous WSL
- **Problème :** `chmod on .../.git/config.lock failed: Operation not permitted`.
- **Pourquoi :** Sur la partition Windows (`/mnt/c/`), WSL ne peut pas appliquer les droits Linux attendus par Git.
- **Correction :** Copier le dossier dans `~/tp-docker` puis j'ai relancer `git init`

<img src="screenshots/NV3/git-err-01-wsl-chmod-init.png" alt="Erreur git init WSL">

<img src="screenshots/NV3/git-02-init-reussi-wsl.png" alt="git init réussi">

#### Erreur 5 — Identité Git, faute de frappe `orgine` et token GitHub
- **Problème :** Commit refusé (`Author identity unknown`) remote mal nommé (`orgine`), puis push refusé avec le mot de passe du compte
- **Pourquoi :** Git avait besoin de mon nom/email le remote devait s'appeler `origin` et github demande un token à la place du mot de passe
- **Correction :** `git config --global`, `git remote rename orgine origin`, puis push avec un personal access token.

<img src="screenshots/NV3/git-err-02-identite-remote-et-token.png" alt="Erreurs Git et authentification GitHub">

## Bilan

Ce TP m'a permis de bien comprendre la différence entre une image et un conteneur, comment garder ses données grâce aux volumes, et comment faire communiquer deux conteneurs sur un même réseau Docker. Passer ensuite à Docker Compose m'a montré à quel point c'est plus simple et plus propre de tout décrire dans un seul fichier pour lancer ou arrêter toute la stack d'un coup.
