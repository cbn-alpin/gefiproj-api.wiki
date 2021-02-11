# Configuration de l'application
Pour lancer l'application il est nécessaire de configurer des variables d'environnement. Celles seront utilisées pour créer à la volée les fichier nécessaires au bon fonctionnement de l'application. Elles seront détaillées plus loin dans cette page.  

## Configuration des bases de données
Le fichier concerné est `config.yml`. Il est créé à partir des variables suivantes:
la chaine de connexion à la base de données est de cette forme `postgresql://user:password@host:port/db_name`

Variables pour la production:
* **DATABASE_PROD_IP**: Adresse de la base de données: `host` dans la chaine de connexion
* **DATABASE_PROD_NAME**: Nom de la base de données: `db_name` dans la chaine de connexion
* **DATABASE_PROD_USER**: Nom d'utilisateur de la base de données: `user` dans la chaine de connexion
* **DATABASE_PROD_PASSWORD**: Mot de passe de la base de données: `password` dans la chaine de connexion
* **DATABASE_PROD_PORT**: Port de connexion à la base de données: `port` dans la chaine de connexion

Variables pour le développement:
* DATABASE_DEV_IP
* DATABASE_DEV_NAME
* DATABASE_DEV_USER
* DATABASE_DEV_PASSWORD
* DATABASE_DEV_PORT

Variables pour les tests:
* DATABASE_TEST_IP
* DATABASE_TEST_NAME
* DATABASE_TEST_USER
* DATABASE_TEST_PASSWORD
* DATABASE_TEST_PORT

* JWT_EXPIRES_IN
* JWT_SECRET
* JWT_TEST_TOKEN

***

## Configuration Google API
Le fichier concerné est `google-credentials.json`. Ce fichier est généré à partir des variables suivantes:
* **GS_TYPE**: l'application utilise le type de compte `service_account`
* **GS_PROJECT_ID**: Identifiant du projet configuré sur Google  link
* **GS_PRIVATE_KEY_ID**: Identifiant de la clé privée
* **GS_PRIVATE_KEY**
* **GS_CLIENT_EMAIL**:
* **GS_CLIENT_ID**
* **GS_AUTH_URI**
* **GS_TOKEN_URI**
* **GS_AUTH_PROVIDER**
* **GS_CLIENT**