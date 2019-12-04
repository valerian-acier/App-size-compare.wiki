# Projet de visualisation de données
## Comparaison des tailles d'applications mobiles et de leur évolution au fil des mises à jour.
Valérian Acier, Anthony Baccuet, Valentin Berger et Guillaume Vanel 

### Recherche de problématique: Comment pourrait-on...
* ... montrer que la taille croissante des applications pousse à la consommation de nouveau téléphones ?
* ... montrer l'impact des applications sur la consommation électrique ?
* ... montrer l'impact de la taille des applications sur leur popularité, ou inversement ?
* ... montrer l'impact du nombre croissant d'applications sur la consommation de nouveau téléphones ?
* ... visualiser l'évolution des ressources hardware nécessaire au fonctionnement des applications ?
* ... visualiser les différents profils d'utilisateurs d'applications mobiles et leurs besoins en terme de ressources hardware, permissions à accorder, etc. ?
* ... comparer les applications alternatives pour un même besoin en fonction des ressources hardware (notamment taille de l'application) nécessaires à leur fonctionnement ?
* ... comparer les différents OS en terme de consommation de données et taille des applications disponibles ?
* ... corréler les performances / attributs des téléphones à l'évolution des applications mobiles ?
* ... s'intéresser au nombre d'applications téléchargées et pas forcément utilisées ?

Choix final : problématique 7 : comparaison des applications équivalente. On se concentrera notamment sur la taille des applications et son évolution au fil des mises à jour. Une comparaison de la même application sur différents OS sera aussi considérée (il s'agit en effet d'alternatives pour un même besoin). Ce projet serait axé vers le grand public, dans un but de permettre la comparaison des applications avant leur téléchargement, et peut-être de l'OS souhaité avant l'achat d'un téléphone.

### Esquisses
Après production d'une dizaine d'esquisses, les esquisses suivantes ont été choisies pour être conservées et représenter une base de travail:
![Esquisse sélectionnée](https://github.com/Sitiel/dataviz/blob/master/image/esquisse.jpg)

### Réflexion sur les données
Données auxquelles nous avons accès:
* Versions d'une application (API)
* Taille d'une aplication (su les différents OS) (API)
* Taille en fonction des versions (web scapping)
* Popularité des applications (API)
* Dates des mises à jour (API ou web scrapping)
* Capacité mémoire des télṕhones (web scrapping)
* Taille des versions des différents OS

Données que nous pouvons générer ou simuler:
* Prédiction de l'évolution future de la taille des applications (à partir des données passées)
* Profils d'applications pour une personne lambda, pour un utilisateur minimaliste ...
* Statistiques d'utilisation (par exemple consommation d'internet) pour certaines applications (à partir de notre propore utilisation).

Parmi ces données, celles que nous utiliserons sont les versions des applications l'évolution de leur taille et leur popularité. Les données des téléphones seront peut-être ajoutées.



### Crazy 8s
![](https://github.com/Sitiel/dataviz/blob/master/image/IMG_20191128_102412.jpg)
![](https://github.com/Sitiel/dataviz/blob/master/image/IMG_20191128_102452.jpg)
![](https://github.com/Sitiel/dataviz/blob/master/image/IMG_20191128_102514.jpg)

### Raffinement
![](https://github.com/Sitiel/dataviz/blob/master/image/IMG_20191128_101615.jpg)

# Contexte du projet

Les questions suivantes représentent les différentes problématique de notre sujet :

1. Comment pourrait-on montrer que la taille croissante des applications pousse à la consommation de téléphones ?
2. Montrer l’impacte des application sur la consommation d'électricité
3. Visualiser la taille des application sur leur popularité ? (popularité en fonction de la taille).
4. Nombre de téléphone vendu par rapport à la croissance du nombre d’applications.
5. Montrer l’évolution des ressources nécessaires aux applications (selon les versions, quelle taille, conso de donnée, …).
6. Visualiser les différents profils d’utilisateur de smartphone et leur besoin. (permissions)
7. Comparer des applications “*équivalentes*” (pour un certains besoin, en fonction de leurs ressources nécessaires).
8. Différence entre les app Play Store que Apple Store.
9. Comparer l’hardware des téléphones en fonction de la date de sortie.
10. Nombre d’applications installées mais jamais utilisées.

La problématique principale est la **question 7** : Comparer des applications “*équivalentes*” (pour un certains besoin, en fonction de leurs ressources nécessaires).

**Les données que nous avons :** Les versions des apps, et leur taille actuel (dernière version).
**Les données que nous souhaitons :** La taille des apps selon leur versions, leurs permissions, leur catégories, leur consommation, selon Google/Apple Store, popularité des applications, dates des mise à jour, mémoire internes des téléphones, profile type, tailles des versions des OS.
**Les données que nous pouvons créer/simuler :** Prédiction des tailles des applications, créer un profile type d'utilisateurs, taille totale d'une mise-à-jour automatique.