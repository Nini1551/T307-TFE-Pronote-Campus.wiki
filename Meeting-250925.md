# 25/09 : Teams - Gembloux
## Présence
* BONOMO Céline - Cliente du TFE ; Business Analyst de l'EPHEC
* HUYBRECHTS Louis - Auteur du TFE

## Questions préparatoires
* **Les contraintes du projet**
  * Sous quel langage est codé StiNet ?
  * En plus de StiNet, du serveur Azure, de la base de données intermédiaires et des 3 serveurs Hyperplanning, y a-t il une autre dépendance au fonctionnement actuel de la gestion des horaires de l'EPHEC.
  * Ce projet dispose-t-il d'un budget ?
  * L'EPHEC dispose-t-elle encore de serveurs libres et aurais-tu une estimation ?
  * Y a-t-il des réglementations dont tu serais au courant qui pourrait concerner ce projet ? (RGPD, ROI de l'EPHEC, charte Communauté Wallonie-Bruxelles, ...)
* **La méthodologie**
  * Pourrions-nous convenir d'une réunion par semaine en plus des éventuelles questions courtes que je pourrais-t'envoyer par message ?
* **La répartition des différents livrables**
  * Pourrions nous convenir d'un premier prototype qui serait le Minimum Viable Product du projet ?
  * Quelles seraient ensuite les itérations suivantes que tu désirerais pour ce projet ? 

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
* S3 : interface entrée professeur + Comparation d'hébergement
* S4 : Envoi d'un batch de données vers Hyperplanning
* S5 : Test de la solution mise en place
* S6 : Critique de la situation de gestion des horaires.

#### Séparation en Sprint

##### Sprint 1 (30/09 - 14/10)

* **03/10** - Soumission du cahier des charges du projet
* Découverte d'**E-perso** et de l'infrastructure de l'EPHEC : de **StiNet**, du serveur **Azure** et de la **base de données intermédiaire**.
* Découverte d'**Hyperplanning**.
* Réalisation de maquettes pour les interfaces utilisateurs.
* Recherche concernant l'offre d'Index Education d'hébergement externe chez eux.
* Mise en place d'un **serveur sur machine virtuelle** et installation d'un Hyperplanning

##### Sprint 2 (14/10 - 28/10)

* Réalisation d'un schéma de base de données et des processus techniques issus de l'intégration des **lignes du temps**
* Réalisation de l'interface d'entrée des professeurs.
* Simulation d'un serveur Hyperplanning hébergé en externe
* Test du serveur avec une méthodologie qui s'approche de celle de l'EPHEC
* Possibilité de modifier une ligne du temps par le professeur sur l'interface.

##### Sprint 3 (28/10 - 11/11)

* Intégration de l'interface d'entrée aux bases de données de l'EPHEC.
* Réception d'un ensemble de **lignes du temps** sur Hyperplanning depuis l'interface utilisateur.
* Test des cas particuliers et adaptation du programme

##### Sprint 4 (11/11 - 25/11)

* Etude critique de la gestion des horaires par l'EPHEC
* Proposition d'autres solutions possibles.
* **25/11** - Soumission de l'analyse
* Gestion de la modification des lignes du temps, hors délai, par les **directeurs de département**

##### Sprint 5 (25/11 - 09/12)

* Notification des modifications hors-délai aux **horairistes**
* Mise en place d'une environnement de test

#### Minimum Viable Product

* Les professeurs doivent pouvoir proposer des lignes du temps pour chacune de leurs activité académiques.
* Le cas des cours commun doit être géré.
* L'ensemble des lignes de temps doit pouvoir être réceptionné sur Hyperplanning par les horairistes.
* Dans les délais, les professeurs doivent pouvoir modifier leur lignes du temps.
* Hors délai, les directeurs de département doivent pouvoir modifier les lignes du temps des cours de leur département.
* Ces modifications hors délai doivent être prises en compte par les horairistes.
* Un comparatif entre les solutions d'hébergement en interne, par l'EPHEC, ou en externe, par Index Education, du serveur d'Hyperplanning doit être proposé à Cécile.
* Un serveur de test doit simuler le comportement d'un serveur Hyperplanning qui serait hébergé en externe par Index education.
* Une critique de la situation actuelle de la gestion des horaires )à l'EPHEC doit être proposée à Cécile afin de l'amener vers des pistes d'améliorations.

  



