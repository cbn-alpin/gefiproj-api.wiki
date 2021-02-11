# Configuration de l'application
Pour lancer l'application il est nécessaire de configurer des variables d'environnement. Celles seront utilisées pour créer à la volée les fichier nécessaires au bon fonctionnement de l'application. Elles seront détaillées plus loin dans cette page.  

## Configuration des bases de données
Le fichier concerné est `config.yml`. Il est créé à partir des variables suivantes:
la chaine de connexion à la base de données est de cette forme `postgresql://user:password@host:port/db_name`


🔐️ Variables d'authentification:
* **JWT_EXPIRES_IN**: Durée de validité des tokens d'accès en nombre de secondes
* **JWT_SECRET**: Clé de chiffrement de pour la signature des tokens d'accès: peut être n'importe quelle chaine de caractère mais doit rester secrète
* **JWT_TEST_TOKEN**: Token de test. Il est utilisé pour lancer les tests sur les ressources qui une authentification nécessitent

🚀️ Variables pour la production:
* **DATABASE_PROD_IP**: Adresse de la base de données: `host` dans la chaine de connexion
* **DATABASE_PROD_NAME**: Nom de la base de données: `db_name` dans la chaine de connexion
* **DATABASE_PROD_USER**: Nom d'utilisateur de la base de données: `user` dans la chaine de connexion
* **DATABASE_PROD_PASSWORD**: Mot de passe de la base de données: `password` dans la chaine de connexion
* **DATABASE_PROD_PORT**: Port de connexion à la base de données: `port` dans la chaine de connexion

🛠️ Variables pour le développement: ces variables ont les même rôles que celles définies plus haut mais cette fois pour l'environnement de développement
* _DATABASE_DEV_IP_
* _DATABASE_DEV_NAME_
* _DATABASE_DEV_USER_
* _DATABASE_DEV_PASSWORD_
* _DATABASE_DEV_PORT_

☢️ Variables pour les tests: ces variables ont les même rôles que celles définies plus haut mais cette fois pour l'environnement de test
* _DATABASE_TEST_IP_
* _DATABASE_TEST_NAME_
* _DATABASE_TEST_USER_
* _DATABASE_TEST_PASSWORD_
* _DATABASE_TEST_PORT_

***

## Configuration Google API
Le fichier concerné est `google-credentials.json`. Ce fichier est généré à partir des variables suivantes et utilise les variables du fichier de configuration qui est généré par [Google API](https://console.developers.google.com/apis/api/sheets.googleapis.com/overview?project=gefiproj-dev) à création du service:
* **GS_TYPE**
* **GS_PROJECT_ID**
* **GS_PRIVATE_KEY_ID**
* **GS_PRIVATE_KEY**
* **GS_CLIENT_EMAIL**
* **GS_CLIENT_ID**
* **GS_AUTH_URI**
* **GS_TOKEN_URI**
* **GS_AUTH_PROVIDER**
* **GS_CLIENT**

Le fichier téléchargé depuis [Google API](https://console.developers.google.com/apis/api/sheets.googleapis.com/overview?project=gefiproj-dev) a le format suivant:
```json
{
  "type": "service_account",
  "project_id": "cxxxxxxxxx08",
  "private_key_id": "6xxxxxxxxxxxxxxxxxc2f5e336xxxxxxxxxf5xx29",
  "private_key": "-----BEGIN PRIVATE KEY-----\nMIxxxxxxxxxxx",
  "client_email": "xx.iam.gserviceaccount.com",
  "client_id": "10xxxxxxxxxxxxxxxxxx8",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/xx.iam.gserviceaccount.com"
}
``` 