## Architecture des sources 📖️
Le dossier `./config` contient les fichiers de configuration de l'application. Le fichier `config.yml` contient les configurations de l'accès à la base de données et du token de connexion. Le fichier `google-credentiels.json` contient les paramètres de connexion à Google API pour la génération de fichier Google Sheet.  
Le dossier `./resources` contient le script pour la création de la base de données, la collection postman et des données d'exemple  
Le dossier `src/api` comporte les packages metier. Chaque dossier à l'exception du dossier `template` et `static` contient 3 types de fichiers:  
- les ressources: répondent à l'appel du client
- les service de base de données: assurent l'interaction avec la base de données par le biais de l'ORM SQLAlchemy
- les entités: représentent les entités de la base de données. Ces fichiers contiennent aussi les entités marshmallow pour la sérialisation des données  

Les dossiers `template` et `static` sont présents pour la gestion de Swagger. Les entrées Swagger sont gérées par le fichier `./src/api/static/openapi.yaml`  
Le dossier `./src/shared` contient des composant partagés notamment les configuration initiales du logger, des tests sur la base de données, la gestion des validations basiques de données envoyées depuis le client  
Le dossier `./tests` contient les tests des packages du dossier `./src/api`. Cette architecture est détaillée plus loin dans cette page  
Le dossier `./var/log` contient un fichier `api.log` qui contient les logs généré par l'exécution de l'application

## Architecture des tests 🧪
Pour pouvoir lancer les tests en intégralité il faut lancer la commande  depuis la racine du projet.
```shell
python -m unittest discover -v -s tests/ -p '*_tests.py'
```
**⚠️ Attention:** Les noms de fichier doivent terminer par `_tests.py` pour respecter le pattern qui permet de lancer tous les tests.  
 
Les tests présents dans le dossier `./tests` sont classés par package correspondant au package source. Par exemple les test sur `.src/api/projets` se trouveront dans le dossier `./tests/projet`. 

