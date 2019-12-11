# Quel est le problème abordé / à quel besoin répondez-vous ?

Ce projet s'intéresse à la comparaison d'applications mobiles équivalentes, notamment sur l'aspect de l'espace mémoire nécessaire à leur téléchargement, et de son évolution à chaque mise à jour. Pour cela, une même application sera comparée avec elle-même sur différents stores (Apple store, Google Play) mais aussi avec des applications répondant aux mêmes besoins.
L'objectif est de permettre un choix informé lors du choix des applications à télécharger parmi les alternatives existantes. En effet, la capacité limitée de la mémoire interne des téléphones contraints souvent le nombre d'applications qu'il est possible d'avoir installées en même temps. Connaître les applications alternatives demandant moins d'espace mémoire, ou ayant une taille n'augmentant pas de manière trop importante au fil des mises à jour permet une utilisation moins contrainte des smartphones, et peut potentiellement aider à choisir un modèle de téléphone ayant une mémoire adaptée aux besoins des applications souhaitées.

# À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?
La visualisation s'adresse au grand public, à tout utilisateur de smartphone. Au travers de notre projet, la sélection et comparaison de différentes applications et différents stores sera effectuée. Un utilisateur pourra sélectionner les applications ou catégories qui l'intéressent pour comparer les solutions qui existent dans ces catégories, ou visualiser l'espace mémoire requis par l'ensemble d'applications sélectionnées. Un utilisateur pourra aussi étudier la taille des mises à jour des applications choisies, afin de se rendre compte à quelle vitesse le besoin en mémoire croît et de se projeter pour considérer ses besoins en termes de modèle de smartphone.

# Sources de données choisies

Les données sur les applications seront récupérées via l'API AppMonsta, permettant de connaître la popularité, taille en mémoire, catégorie, etc. des applications. Afin de connaître la taille de chacune des mises à jour des applications choisies, un web scrapping sera effectué sur les informations du site https://androidapksfree.com/. De nombreuses autres APIs ou site web peuvent être utilisés, la plupart gratuits, au moins pour une partie des informations ou sur une période d'essai suffisante.
Si au final nous n'arrivons pas à correctement exploiter ces sources de données, nous avons toujours la possibilité d'effectuer ces mesures en téléchargeant directement les applications. Cela réduira le nombre d'applications et de versions dont nous pourrons récupérer les données, mais cela reste une solution de secours.

# Travaux importants liés au projet 

## Premier projet : https://sensortower.com/blog/ios-app-size-growth
C'est un article reprenant les idées que l'on souhaite faire ressortir dans notre visualisation pour les applications sur iOS, cela met en évidence l'évolution de la taille des principales applications sur l'App store.
En revanche elle ne donne aucune informations sur les applications Android et les visualisations ne restent que très sommaires avec aucune interaction possible et des informations très limitées. C'est un article publié par l'entreprise "sensortower" qui est en faite une publicité pour leurs donnés (payante) car ils proposent justement une base de données complète sur entre autres l’évolution de tailles des applications.

## Deuxième projet : https://sweetpricing.com/blog/2017/02/average-app-file-size/
Un deuxième article mettant en évidence cette fois-ci les différentes catégories d'applications et leurs tailles moyennes, et comparant aussi la taille moyenne des applications sur iOS et sur Android, qui est aussi une information que l'on souhaite prendre en compte et mettre en évidence dans notre visualisation.
Comme pour l'article précédent les visualisations sont simplement des images et donc aucune interaction possible. Un autre point négatif est qu'à aucun moment la source des données n'est mentionnée donc aucun moyen de vérifier la fiabilité des chiffres. Les graphiques manquent aussi de précision, certains axes n'ont même pas de légende.

## Troisième projet : https://www.productchart.com/smartphones/
Une des fonctionnalités envisagées est de permettre à un utilisateur de définir son utilisation sur son téléphone pour lui indiquer quels téléphones sont adaptés en termes de stockage et dans combien de temps sera-t-il obsolète en suivant l'évolution de la taille des applications, cette visualisation met en évidence les différents téléphones existant avec leurs stockages et leurs prix.
La visualisation est très intéressante et fait bien ressortir l'impact de chaque filtre avec des animations, cependant elle ne permet que de comparer des téléphones, ce qui dans notre cas n'est pas seulement ce qui nous intéresse vu que l'on souhaite aussi faire ressortir la taille des différentes applications.

# Organisation
La communication au sein du groupe est assurée par un serveur discord mis en place dans ce but. 

Pour faciliter le développement, nous mettons en place un trello, qui est un tableau pour la gestion de projet et qui nous permet de créer des tâches et de les attribuer. Nous allons ainsi attribuer les différentes tâches à réaliser à chaque membre du groupe en fonction de ses affinités, et nous pourrons ainsi suivre l'évolution du développement et voir quelles sont les différentes tâches qui posent problème et nous pencher à plusieurs sur celles-ci.

Les codes seront partagés sur ce répertoire github afin d'assurer la gestion de versions.
Pour chaque fonctionnalité représentée par une tâche trello une branche sera faite et lorsque que la fonctionnalité sera prête elle sera margée à la branche principale et la tache trello sera déplacée dans la partie terminée.

Cette communication efficace permettra de s'organiser de manière flexible en partageant l'information de ce qui a été effectué par chacun à tout moment.

Plusieurs parties vont être nécessaires pour le bon fonctionnement du projet.
* Récupération des données
* Prétraitements des données
* Interface D3 sélection Applications mobiles
* Interface D3 sélection téléphone
* Animations et interactions D3

# Esquisses finales
Les esquisses finales sont disponibles dans la partie raffinement de la [Séance 1](https://github.com/Sitiel/dataviz/wiki/S%C3%A9ance-1).
