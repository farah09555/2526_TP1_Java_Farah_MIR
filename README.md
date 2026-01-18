**📘 TP 1 – Gestion d’Aéroports en Java
Projet : tp_1**


**🛫 1. Objectif du projet**

Ce TP a pour but de manipuler les bases de la programmation orientée objet en Java à travers un cas concret :
modéliser des aéroports, charger une base de données réelle, et effectuer des recherches géographiques.

Les objectifs pédagogiques sont :

Créer et manipuler des classes Java (attributs, getters/setters, méthodes).

Lire un fichier CSV et construire une liste d’objets.

Implémenter une méthode de calcul de distance entre deux points géographiques.

Rechercher un aéroport par code IATA.

Trouver l’aéroport le plus proche d’une position donnée.

**🧱 2. Structure du projet**

tp_1/
│
├── src/
│   ├── Aeroport.java
│   ├── World.java
│   └── main.java
│
├── data/
│   └── airport-codes no comma.csv
│
└── .gitignore

**✈️ 3. Description des classes**

**Aeroport.java:**

Cette classe représente un aéroport avec :

- nom
- latitude
- longitude
- code IATA

Elle contient également :

- une méthode calculDistance(Aeroport a) utilisant une formule géographique (approximation de la distance orthodromique).

- une méthode toString() pour afficher un aéroport sous forme lisible.

👉 Rôle : modéliser un aéroport et permettre le calcul de distances entre deux aéroports.


**World.java :** 

Cette classe charge automatiquement un fichier CSV contenant des milliers d’aéroports.

Fonctionnalités :

- Lecture du fichier airport-codes no comma.csv

- Filtrage : seuls les large_airport sont conservés

- Création d’une liste d’objets Aeroport

- Méthode findByCode(String code)  
→ renvoie l’aéroport correspondant au code IATA

- Méthode findNearest(double lat, double lon)  
→ renvoie l’aéroport le plus proche d’une position donnée

👉 Rôle : représenter le “monde” des aéroports et fournir des outils de recherche.

**main.java :**

Programme de test permettant de :

- Créer des aéroports manuellement

- Tester getters/setters

- Charger les aéroports depuis World

- Rechercher un aéroport par code

- Trouver l’aéroport le plus proche de Paris

- Calculer la distance entre Paris et cet aéroport

👉 Rôle : démontrer le fonctionnement du projet.

**📊 4. Résultats obtenus** 

Lors de l’exécution, le programme affiche :

- Les informations des aéroports créés manuellement

- Les valeurs retournées par les getters/setters

- Le nombre de grands aéroports chargés depuis le CSV

- L’aéroport correspondant au code IATA “CDG”

- L’aéroport le plus proche de Paris (coordonnées données)

- La distance entre Paris et cet aéroport


**🧠 5. Interprétation et analyse**

Le chargement du fichier CSV fonctionne correctement et permet de manipuler une base de données réelle.

La méthode calculDistance utilise une approximation correcte basée sur la formule de la distance orthodromique.

La recherche par code IATA est efficace grâce à une simple boucle sur la liste.

La recherche de l’aéroport le plus proche fonctionne en comparant toutes les distances.

Le projet illustre bien les concepts fondamentaux :

- encapsulation

- manipulation de listes

- parsing de fichiers

- calculs mathématiques

- tests unitaires simples via main

Ce TP constitue une bonne base pour aller vers :

- des structures de données plus avancées,

- des interfaces graphiques,

- ou des API de géolocalisation.