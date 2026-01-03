## Présentation du projet
GL02 Cronix a été développé dans le souci d'accompagner les enseignants dans l'appropriation de nouveaux moyens d'évaluation par l'informatique. Il s’agit d’un outil en ligne de commande permettant aux administrateurs et aux enseignants de créer des évaluations au format GIFT, pour la gestion et la préparation de tests et examens en ligne.



## Environnement
Systèmes d’exploitation compatibles: Windows et Linux
Dépendance système : [Node.js](http://node.js/)
Autres dépendances nécessaires : canvas 3.2.0 et bcrypt 6.0.0 contenues dans [package.js](http://package.js/)
L’IDE utilisé dans le développement du projet est Visual Studio Code


## Organisation du code
On distingue notamment les dossiers :  
asserts : représentations visuelles de l’organisation du code
auth : identifiants des comptes Etudiant, Enseignant et Gestionnaire
data : banque de questions sous format GIFT
exports_profilage_png_csv : exports en PNG et CSV 
profils : profils de questions sous format JSON
results : fichiers JSON des examens
review : fichiers GIFT des examens
vCards : fichiers vCard générés pour les enseignants
node_modules : modules [Node.js](http://node.js/) installés
[package-lock.js](http://package-lock.js/) et [package.js](http://package.js/) : dépendances à installer
[README.md](http://readme.md/) : guide d’utilisation et description
src : code source principal avec
[authManager.js](http://authmanager.js/) : gestion de l’authentification
[config.js](http://config.js/) : exports des chemins du projet
[cli.js](http://cli.js/) : interface pour le choix du profil et lancement des fonctionnalités
Le dossier output: outils d’affichage et génération de fichiers
Le dossier core : logique métier (construction et parsing des fichiers GIFT; classification, recherche et affichage des questions; calcul et comparaison des profils; …)


## Lancement
Après installation des dépendances avec la commande “ npm install “:
Lancez la commande node [cli.js](http://cli.js/) dans le répertoire src/cli ;

## Pistes d’évolution
Possibilité pour un enseignant de remplir son profil
Création de listes de fichiers profil et examen disponibles pour la sélection des fichiers à charger
Réaction du programme lors de l’import d’un fichier sans extension en entrée
Refonte du système de génération de fichier VCard : besoin d’un fonctionnement plus intuitif.
Rendre les mots de passe invisibles lorsque l’utilisateur les rentre.