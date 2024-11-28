### Objet composite : Recherches

## 1-Comprendre l'objet composite 

L’objet composite est un modèle de conception (design pattern), appartenant à la catégorie structurelle, qui permet de traiter un groupe d’objets de la même manière qu’un objet individuel. Il est souvent utilisé pour représenter des structures hiérarchiques comme des arbres
Il facilite également les opérations comme l’ajout, la suppression ou le traitement d’un ensemble d’éléments de manière uniforme

# Force : 
Simplifie gestion des structures complexes
Permet d’ajouter ou de retirer des composants dynamiquement
Facilite la réutilisation et l’extension du code

# Faiblesse : 
Peut devenir coûteux si structure très profonde
Complexifie gestion des comportements spécifiques si les objets diffèrent beaucoup

# Principe : 
Chaque objet dans la hiérarchie partage une interface commune
Il y a 2 types d’objets : 
Composants simples (leaf) : objet sans sous-éléments
Composants composites (composite) : conteneurs qui regroupent d’autres composants (simples ou composites)

## 2-Peudo-code


## 3-Contexte concret
Un cas réel : une arborescence de fichiers et de dossiers
Dossier Racine
Dossier “Documents”
Fichier “CV.pdf”
Fichier “Rapport.docx”
Dossier “Images”
Fichier “photo.jpg”


## 4-Contexte d’application 
Autres cas : 
Gestion de menu dynamiques dans une app web
Modélisation de structure d’organisation
Organigramme : structure hiérarchique d’une entreprise
Jeux vidéo : gestion d’objets graphiques


## 5-Problematique
Comment structurer et gérer efficacement des données hiérarchiques dans un projet ?
Quels avantages offre l’objet composite par rapport à d’autres approches?
Comment simplifier le code tout en conservant la modularité ?
Comment représenter efficacement une structure hiérarchique  d’objets tout en permettant leur manipulation uniforme

## 6-Solutions 
Illustrer solution possible en pseudo-code
Préparer une comparaison entre objet composite et autre approches (structures imbriqué simples)
Identifier meilleures pratiques pour implémenter ce modèle

Recherches Flavio : 

Contexte : 

Les objets composites font référence au patron composite (design pattern Composite) qui permet d’avoir une structure récursive arborescente. (exemple : dossier, sous-dossiers et fichiers). Elle permet d’organiser et regrouper des objets de différentes classes gardant la même fonctionnalité abstraite, et de les manipuler plus simplement.

On peut prendre pour exemple une interface graphique. Cette interface a des conteneurs, des zones de textes, des boutons, et des conteneurs peuvent contenir tous ces objets à la fois. Il faut imaginer un arbre, avec les feuilles étant des objets qui n’ont pas de sous-éléments. Un patron composite permettrait de garder une structure uniforme dans le code, de les manipuler uniformément (chaque objet peut avoir une méthode rendu(), et il suffirait juste d’appeler cette méthode pour tous).

Problématique : 

Comment concevoir un système permettant de traiter de manière homogène des objets, tout en facilitant leur manipulation et leur extensibilité ? 
Sans modèle structuré, le code finit chaotique, difficile à maintenir et peu modulable. De plus, il devient compliqué d’ajouter des objets sans rendre le code encore plus dense.

Solution : 

L’utilisation du patron composite est une bonne approche à ce problème, car elle permet de regrouper tous les objets sous un même schéma d’implémentation, avec un comportement par défaut défini par le composant, ainsi que de conserver une hiérarchisation des éléments.

Mettre en oeuvre : 



Infos supplémentaires : 

Limitations : si les objets composite sont très complexes, le code peut être dense et difficile à comprendre, nécessite que les objets ont un comportement plus ou moins similaire

Wiki : sur github, 1 seul repo pour les deux modèles de conception





