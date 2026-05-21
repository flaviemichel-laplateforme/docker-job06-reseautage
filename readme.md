# Job 06 - Architecture Multi-Conteneurs (Node.js, Nginx, MySQL)

## 🚀 Lancement de l'infrastructure

Pour démarrer le projet complet en incluant l'outil d'administration (adminer):
`docker compose --profile tools up -d --build`

## 🌐 Ports et Services

- **Frontend (Nginx)** : `http://localhost:8080`
- **Backend API (Node.js)** : `http://localhost:3000`
- **Base de données (MySQL)** : Port `3306` (Réseau interne `app-network`)
- **Administration (Adminer)** : `http://localhost:8081`

## 📸 Démonstrations et Tests

### Structure du projet

![structure projet](images/structure-projet.png)

### Accès au Frontend (Nginx)

L'interface web communique avec succès avec l'API.
Accès au frontend via http://localhost:8080 affichant l'état de
l'API.
![Frontend Web](images/Le%20Frontend.png)

Route status avec heure
![Route avec heure](images/route-api-status-heure.png)

### Accès au backend via http://localhost:3000

Route / : Retourne un message de bienvenue.
![Backend /](images/backend.png)

Route /api/status : Vérifie le statut de la base de données
et retourne l'heure actuelle par une api (voir fichier
server.js).
![Backend api/status](images/localhost-3000-api-status.png)

### Accès à l'API (Node.js)

L'API interroge la base de données et renvoie le statut en JSON.
![Backend API](images/backend.png)

### Interface d'Administration

Lorsque la commande avec le profil n'est pas exécuté , Adminer ne s'ouvre pas
![Erreur chargement adminer](images/erreur-connexion-profil-non-lancé.png)

Commande utilisé pour lancer le profil
![Commande profil adminer](images/commande-pour-lancer-le-profil.png)

Accès à Adminer via http://localhost:8081
Connexion réussie à Adminer avec les identifiants configurés.
![Adminer](images/adminer-connexion-réussi.png)

### 4. Infiltration du conteneur MySQL

Accès à mysql via http://localhost:3306 :
Accès refusé via le navigateur (HTTP sur port 3306)
![erreur (HTTP sur port 3306)](images/erreur-mysql.png)

infiltration réussie via le terminal avec la commande `docker compose exec database bash` et exécution de `SHOW DATABASES;`.
![Terminal MySQL](images/conexion-mysql.png)

### Erreurs rencontrés

Construction qui reste figé après utilisation docker compose up -d --build
![Erreur majuscule](images/erreur-lors-lancement.png)

Erreur trouvé : Dans le docker compose nginx:alpine avait une majuscule Nginx:alpine
Après correction , la commande retapé et le build à fonctionné.

![DEBUG](images/correction-erreur-nginx-avec-majuscule.png)
![DEBUG construction](images/construction-reste-figer.png)
