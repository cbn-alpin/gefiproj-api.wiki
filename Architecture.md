## Architecture des sources 📖️
Le dossier `./config` contient les fichiers de configuration de l'application. Le fichier `config.yml` contient les configurations de l'accès à la base de données et du token de connexion. Le fichier `google-credentials.json` contient les paramètres de connexion à Google API pour la génération de fichier Google Sheet. Le fichier `logging.yml` contient la configuration pour le logger Flask.  
Le dossier `./resources` contient le script pour la création de la base de données, la collection postman et des données d'exemple.  
Le dossier `./src/api` comporte les packages metier. Chaque fils de ce repertoire à l'exception d `template` et `static` contient 3 types de fichiers:  
- les ressources: recoivent et répondent aux appels du client.
- les entités: représentent les entités de la base de données. Ces fichiers contiennent aussi les entités marshmallow pour la sérialisation des données.
- les service de base de données: assurent l'interaction avec la base de données par le biais de l'ORM SQLAlchemy.
- les services de validation: vérifient et valident les types des données reçues depuis le client avant de exécuter la suite des traitements.

Les dossiers `./src/api/template` et `./src/api/static` sont présents pour la gestion de Swagger. Les entrées Swagger sont gérées par le fichier `./src/api/static/openapi.yaml`.  
Le dossier `./src/shared` contient des composants partagés notamment les configurations initiales du logger, des tests sur la base de données, la gestion des validations basiques de données envoyées depuis le client. Le fichier `./src/shared/config.py` est chargé d'écrire le contenu des fichiers de configuration `./config/config.yml` et `./config/google-credentials.json`.  
Le dossier `./tests` contient les tests des packages du dossier `./src/api`. L'architecture des tests est détaillée dans la section **Architecture des tests 🧪**.  
Le dossier `./var/log` contient un fichier `api.log` qui contient les logs générés par l'exécution de l'application. Le chemin de ce fichier est configuré à l'aide de l'entrée `logging/pathes/storage` du fichier `./config/config.yml`.

## Architecture des tests 🧪
Pour pouvoir lancer les tests en intégralité il faut lancer la commande suivante depuis la racine du projet.
```shell
python -m unittest discover -v -s tests/ -p '*_tests.py'
```
**⚠️ Attention:** Les noms de fichier doivent terminer par `_tests.py` pour respecter le pattern qui permet de lancer tous les tests.  
 
Les tests présents dans le dossier `./tests` sont classés par package correspondant au package source. Par exemple les test sur `.src/api/projets` se trouveront dans le dossier `./tests/projets`. 

