Présentation
Le projet "Calcul de Moyenne et Gestion de Température" est une application développée en Python visant à offrir deux fonctionnalités principales dans un même environnement :

Le calcul automatique de moyennes à partir d’un ensemble de données numériques (notes, mesures, etc.).

La gestion et le suivi des températures, avec possibilités de lecture de capteurs, d’analyse de seuils critiques et de visualisation graphique.

Ce projet peut être utilisé dans un contexte éducatif, domotique, ou pour des besoins d’analyse de données environnementales.

Objectifs
Proposer un outil simple pour l’analyse de séries numériques.

Implémenter un système de mesure et d’alerte sur des températures mesurées.

Intégrer des modules Python modulaires et réutilisables.

Fonctionnalités
1. Calcul de Moyenne
Lecture de données en entrée (manuel, fichier ou liste prédéfinie).

Calcul de la moyenne arithmétique.

Affichage du résultat avec formatage.

Possibilité d’intégrer des pondérations ou coefficients.

2. Gestion de Température
Lecture de température (aléatoire ou via capteur).

Détection de seuils critiques (ex. au-dessus de 35°C).

Alerte console ou notification système.

Enregistrement des mesures (fichier texte ou CSV).

Visualisation possible avec matplotlib.

Technologies utilisées
Python 3.x

Bibliothèques :

random (simulations de température)

matplotlib (graphiques)

datetime, csv, etc.

Perspectives d’évolution
Intégration de capteurs physiques (ex. DHT22 avec Raspberry Pi).

Interface graphique en Tkinter ou via une interface web (Flask).

Exportation automatique des résultats.

Gestion multi-utilisateurs et stockage en base de données.
