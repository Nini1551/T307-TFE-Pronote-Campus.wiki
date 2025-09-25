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

### Corrections

* Le **cadre** n'est pas l'ensemble des lignes du temps mais bien le **cadre académique** soit l'ensemble des unités d'enseignement et de leurs activités d'apprentissage d'une année académique au sein d'institution EPHEC.
* Céline BONOMO est bien la **Business Analyst** de l'EPHEC.
* L'EPHEC **n'héberge pas trois serveurs Hyperplanning** mais bien qu'**un seul répartie en trois applications** : une pour l'**année courante**, une pour l'**année précédente**, une de **test**.

### Contraintes du projet

#### Contraintes techniques

* **StiNet**, le logiciel de gestion administrative de l'EPHEC, est une application **Windows Forms** codée via le langage de programmation **C#**.
* En plus du logiciel propriétaire **StiNet**, d'un serveur **Windows Azure**, d'une **base de données intermédiaire** qui synchronise les deux précédents entre eux et des trois serveurs **Hyperplanning**, il existe un **web service** qui duplique les horaires directement au sein d'une table **Outlook Calendar**.
* Afin de concevoir et tester le projet, l'EPHEC peut me fournir les **machines virtuelles** nécessaires et pourrait, si le choix est assez bien justifié, allouer un **budget** pour l'utilisation de logiciels tiers.

#### Contraintes organisationnelles

* La mise en place des horaires répond à un calendrier et des échéances.
* Dans les faits, il y a toujours des modifications qui se font hors-délais pour cause d'erreur et de re répartition des **activités académiques**.

#### Contraintes légales et réglementaires

* Les règles principales à suivre sont le **RGPD**, ou **Règlement général sur la protection des données**.
* Les **accès doivent être limités au minimum** en fonction des rôles.
* Tous les utilisateurs font partie du personnel de l'EPHEC. Ils ont donc **signer**, au sein de leur contrat, une **clause de confidentialité**.
* Les nouveaux utilisateurs reçoivent un rappel informel à garder les informations internes à l'EPHEC **confidentielles**.

### Méthodologie vis à vis de la cliente

* Une **réunion par semaine** afin de faire un retour sur ce qui a été fait et un suivi sur ce qui est à faire et comment le faire.
* Céline est disponible par message pour les questions demandant des réponses courtes.

### Fonctionnalités du projet

#### Epic 1 - Encodage des lignes du temps

* Par soucis de **faciliter de gestions des rôles**, Tous les professeurs peuvent modifier toutes les lignes du temps.
* Une **ligne de temps** non-complétés par un de ses **professeurs responsables** doit avoir une **valeur par défaut**.
* **Par défaut**, une **activité académique** compte **2 heures de cours** durant **12 semaines** par **quadrimestre**.
* Céline propose d'intégrer les **lignes du temps** aux **fiches de cours**, les récapitulatifs des différentes activités académiques.
* Un **cours commun** est une **activité d'apprentissage** donnée en même temps à des classes issus de **départements différents**.
* Il faut prévoir une gestion dédié aux **cours communs**.
* Il pourrait être intéressant de modifier le nombre d'heures de toutes les semaines pour une même sous-activité d'une ligne du temps en même temps. Il s'agirait d'une **modification globale**.
* Cette **modification globale** sera ensuite affinée par le **professeur responsable**.

#### Epic 2 – Intégration technique à l’infrastructure actuelle de l'EPHEC

* Pour le **monitoring** de l'**intégration des horaires** au sein de l'**infrastructure de l'EPHEC**, il existe actuellement uns solution qui permet de récupérer un **fichier Excel**, d'extension ***.xlsx***, qui récapitule le **cadre académique**.
* Il pourrait être intéressant d'intégrer le **module de ligne du temps** au sein de cette solution de **monitoring**.
* Céline évoque la possibilité de, lors de l'intégration, se passer complètement de **StiNet** pour ne lier le serveur **Hyperplanning** qu'au serveur **Azure**.

#### Epic 3 - Modification et suivi des lignes du temps

* Les **lignes du temps** peuvent être modifiées à tout moment par les **professeurs** jusqu'à une **date limite** issue du **calendrier académique**.
* Après cette **date limite**, les modifications des lignes du temps ne pourront être faites que par les **directeurs de département** qui devront être mis au courant par les **professeurs**.
* Les **horairistes** doivent être mis au courant de ces **modifications hors délais**.

#### Epic 4 – Analyse comparative des modes d’hébergement d’Hyperplanning

* L'**hébergement externe de Hyperplanning** par **Index Education** à un coût qui ne pourra pas être justifié par ce Travail de Fin d'Etudes.
* Au lieu de tester un **hébergement externe d'Hyperplanning**, il serait possible de **simuler cet hébergement externe** via une **machine virtuelle**, un serveur issu de l'EPHEC, et de lui donner des contraintes et caractéristiques proches de celles d'**Index Education**.

#### Epic 5 – Étude critique de la situation actuelle

* **CELCAT** est un logiciel concurrent à **Hyperplanning** qui permet la gestion d'horaires académiques. Il est utilisé par l'ULiège, entre autres.
* Céline souhaiterait la mise en place d'un **environnement de test de l'infrastructure de l'EPHEC**. Cependant, ceci sort du cadre de ce Travail de Fin d'Etudes.

### Itérations du projet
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

  



