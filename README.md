NOM: wega kenmoe
PRENOM: othniel thomas
MATRICULE: 24G2994


📘 Projet Java – Exercices de Programmation Orientée Objet

Ce projet regroupe plusieurs exercices Java illustrant les concepts fondamentaux de la programmation orientée objet (POO) :
constructeurs, méthodes d’instance et de classe, encapsulation, héritage, polymorphisme et redéfinition de méthodes.

🧩 Contenu du projet

Le projet est composé de plusieurs parties indépendantes.

1️⃣ Classe Point
🎯 Objectif

Manipuler des points dans un plan 2D.

✨ Fonctionnalités

Attributs : x, y

Constructeurs :

Par défaut (0,0)

Avec paramètres

Par copie

Méthodes :

deplacer(dx, dy) : déplace le point

distance(Point p) : calcule la distance entre deux points

afficher() : affiche les coordonnées

📄 Classes associées

Point

TestPoint : teste la création, l’affichage, la distance et le déplacement des points

2️⃣ Classe Division
🎯 Objectif

Différencier méthodes de classe (static) et méthodes d’instance.

✨ Fonctionnalités

diviser_classe(a, b) : méthode statique

diviser_instance(a, b) : méthode d’instance

📄 Classes associées

Division

TestDivision

3️⃣ Hiérarchie Voiture
🎯 Objectif

Illustrer l’héritage et la redéfinition de méthodes.

🚗 Classe Voiture

Attributs :

puissance

état de démarrage

vitesse

Méthodes :

demarrer()

accelerer()

afficher()

⚡ Classes dérivées

VoitureElectrique

Attribut supplémentaire : typeChargeur

VoitureCarburant

Attribut supplémentaire : typeCarburant

📄 Classe de test

TestVoiture : démontre le polymorphisme et l’utilisation des voitures

4️⃣ Hiérarchie Animal
🎯 Objectif

Mettre en pratique le polymorphisme, la redéfinition (@Override) et toString().

🐾 Classe de base Animal

Attribut : nom

Méthodes :

crier()

getters / setters

toString()

🐶 Classes dérivées

Pangolin

PangolinALongueQueue

Canard

Prof

Chaque classe redéfinit la méthode crier() selon son comportement.

📄 Classe de test

TestAnimal :

Utilise un tableau d’Animal

Montre le polymorphisme

Affiche les cris et les représentations textuelles

▶️ Exécution

Chaque partie possède sa propre classe main.

Exemple :

javac TestPoint.java
java TestPoint


Même principe pour :

TestDivision

TestVoiture

TestAnimal

🧠 Concepts POO abordés

✅ Classes et objets

✅ Constructeurs (par défaut, paramétrés, par copie)

✅ Encapsulation

✅ Héritage

✅ Polymorphisme

✅ Méthodes static vs méthodes d’instance

✅ Redéfinition (@Override)

✅ toString()

📌 Remarque importante

Chaque classe public doit se trouver dans un fichier .java portant le même nom pour une compilation correcte.
