# 25/09 : Teams - Gembloux
## Présence
* BONOMO Céline - Cliente du TFE ; Chef de projets informatiques de l'EPHEC
* HUYBRECHTS Louis - Auteur du TFE

## Questions préparatoires
- Quelles sont les différentes contraintes du projet ?
  - A quel degré de nouveaux ajouts technologiques pourraient se faire ?
  - Y a-t-il un budget envisageable dans l'application des solutions du projet ?
  - Y a-t-il des échéances quelconques d'ici janvier de cette année ? D'ici juin ? D'ici aout ?
  - Quelles sont les réglementation légales appliquées pour le moment ? (RGPD, ROI de l'EPHEC, charte Communauté Wallonie-Bruxelles, ...)
- Peut-on envisager un rythme de réunion ? (hebdomadaire où toutes les deux semaines)
- Peut-on envisager un planning de remise ?
  - Quelles seraient les caractéristiques d'un premier prototype, ou **Minimum Viable Product** ?
  - Peut-on ensuite prioriser les différents ajouts en fonctionnalités ?  

## Compte-Rendu

### Contraintes du projet

#### Contraintes techniques

* **StiNet**, le logiciel de gestion administrative de l'EPHEC, est une application **Windows Forms** codée via le langage de programmation **C#**.
* En plus du logiciel propriétaire **StiNet**, d'un serveur **Windows Azure**, d'une **base de données intermédiaire** qui synchronise les deux précédents entre eux et des trois serveurs **Hyperplanning**, il existe un **web service** qui duplique les horaires directement au sein d'une table **Outlook Calendar**.
* Afin de concevoir et tester le projet, l'EPHEC peut me fournir les **machines virtuelles** nécessaires et pourrait, si le choix est assez bien justifié, allouer un **budget** pour l'utilisation de logiciels tiers.
* Celcat: concurrent hyperplanning

#### Contraintes organisationnelles

* En mars, les **horairistes** reçoivent le **cadre** au moins du premier quadrimestre de l'année suivante.
* MODIFICATIONS DE DERNIERES MINUTES TOUJOURS

#### Contraintes légales et réglementaires

* Les règles principales à suivre sont le **RGPD**, ou **Règlement général sur la protection des données**.
* Les **accès doivent être limités au minimum** en fonction des rôles.
* Les nouveaux utilisateurs reçoivent un rappel informel de garder les informations internes à l'EPHEC **confidentielles**. [A COMPLETER]

### Méthodologie vis à vis de la cliente

* Une **réunion par semaine** afin de faire un retour sur ce qui a été fait et un suivi sur ce qui est à faire et comment le faire.
* Céline est disponible par message pour les questions demandant des réponses courtes.
* Céline est business analyst de l'EPHEC.

### Fonctionnalités du projet et itérations de celui-ci.

* Modification limitée dans le temps par les professeurs : 
  * Modification manuelles de l'horairistes / du Directeur de département
* Schéma ligne du temps par défaut : 12 semaines 2h/semaine
* Solution de monitoring des ACTA
* Test hébergement externe : pas en réel car pas le budget suffisant ==> Solution : simulation avec une VM interne qui se comporterait comme externe.
* Serveurs de tests ==> Pas le temps.
* Points d'entrées ==> Fiche de cours ?
* Cours commun =  cours donnés pour plusieurs promotions de sections différentes
* Comment gérer cours commun ?
* Plusieurs interfaces : 1 globale, 1 précise
* Connexion Hyperplanning avec Azure
* cadre != ensemble

#### Itérations
* S1 : Exploration point dentree + point de sortie 
* S2 : premiere Maquette + process
* S3 : interface entrée professeur + Comparation d'hébergement
* S4 : Envoi d'un batch de données vers Hyperplanning
* S5 : Test de la solution mise en place
* S6 : Critique de la situation de gestion des horaires.

#### MVP
* Simple et clair pour les utilisateurs finaux (professeurs + horairistes)
* Ligne de temps pour cours et cours commun
* Ligne du temps envoyés par package (date limite)
* Envoi unitaire de ligne du temps via update
* Comparatif hebergement : argumentation + exemple interne simulé
* Critique situation actuelle : argumentation avec pistes daméliorations

  



