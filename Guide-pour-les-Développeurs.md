Bienvenue dans le Guide pour les Développeurs du Projet GL02_A23. Ce guide vise à fournir aux développeurs une compréhension approfondie de l'organisation du code existant et à explorer les pistes d'évolution à moyen terme.

## Organisation du code :

Le code destinés à la reconnaissance des commandes ainsi que des méthodes de fonctionnement se situe dans le main.js . La technologie [Caporal](https://caporal.io/) a été utilisé pour traité les différentes commandes. Chaque commande y est inclus et redirige vers l'implémentation de celle-ci.

Le programme est organisé en modules pour une meilleure modularité et facilité de maintenance. Voici une vue d'ensemble de la structure du dossier :

data: Contient les fichiers de données.
node_modules: Les dépendances externes.
src:
TestQuestionnaire.js: Module pour les tests du questionnaire.
GiftParser.js: Module pour parser les fichiers GIFT.
QuestionType.js: Module définissant les types de questions.
Question.js: Module pour représenter une question.
vcardGenerator.js: Module pour générer des VCards.
histoQuestionaire.js: Module pour afficher un histogramme.
objectsToGIFT.js: Module pour convertir des objets en format GIFT.



## Bonnes Pratiques :


Modularité :

Veillez à maintenir la modularité du code. Si de nouvelles fonctionnalités sont ajoutées, envisagez de créer de nouveaux modules ou de réorganiser le code pour éviter une complexité excessive.

Gestion Erreurs :
 
Continuez à améliorer la gestion des erreurs pour rendre le programme robuste. Ajoutez des messages d'erreur clairs et informatifs pour faciliter le débogage.

## Pistes d'Évolution à Moyen Terme : 

Interface Utilisateur : 

Envisagez de développer une interface utilisateur graphique pour rendre le programme plus convivial.

Base de Données :

Intégrez une base de données pour stocker les questionnaires et les résultats, offrant une meilleure extensibilité.

Fonctionnalités Avancées :

Ajoutez des fonctionnalités avancées telles que la génération automatique de questionnaires, l'exportation vers d'autres formats, etc.




