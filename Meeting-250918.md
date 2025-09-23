# 18/09 : EPHEC - Louvain-la-Neuve - L101
## Présence
* BONOMO Céline - Cliente du TFE ; Chef de projets informatiques de l'EPHEC
* HUYBRECHTS Louis - Auteur du TFE

## Questions préparatoires
**/**

## Compte-Rendu

### Contexte
* L'EPHEC est organisé en **secteurs**, eux mêmes composés de **départements** répartis sur plusieurs **implantations**.
* Chaque secteur a son historique et des méthodes de fonctionnement propres.
* Le système administratif est piloté par le logiciel propre interne **StiNet**.
* Les données sont synchronisées avec une **base de données Azure**, via une **base intermédiaire de synchronisation** propre.
* Les **horaires** sont actuellement gérés via **Hyperplanning**, outil de la suite **Index Education**, à partir des données exportées de StiNet. Ceux-ci sont organisés et mis en place par les **horairistes**.

### Objectif
Mme BONOMO souhaite **faciliter le travail des horairistes**.

#### "Lignes du temps"
* Une **ligne du temps** est un outil qui permet à chaque **professeur** de répartir les **heures** qu'il a de disponible pour une **activité d'apprentissage** sur les différentes **semaines** d'un **quadrimestre**. 
* Une **activité d’apprentissage** appartient à une **unité d’enseignement**.
* L’**activité** doit pouvoir être subdivisée en **sous-activités**.
* Chaque **sous-activité** doit être accompagné d'un **commentaire** qui doit permettre de préciser la nature de celle-ci aux horairistes comme le type de local nécessaire ou du matériel spécifique.
* L’ensemble des lignes du temps de tous les professeurs pour une année académique constitue le **cadre** de cette année académique
* Les lignes du temps encodées dans l’interface doivent être ajoutées à **StiNet**.
* Elles doivent être synchronisées avec la base **Azure**.
* Elles doivent être exportées vers **Hyperplanning** afin d’être intégrées dans le travail quotidien des horairistes.
* Les lignes du temps doivent pouvoir être modifiées par les professeurs.
* Les horairistes doivent être notifiés des modifications pour ajuster l’horaire en cours.

#### Hébergement d’Hyperplanning
* Actuellement, l'**hébergement** d'Hyperplanning est **interne** à l'EPHEC.
* L'hébergement se fait sur **3 serveurs** différents : un pour l'**année en cours**, un pour l'**année précédente** et un de **test**.
* **Index Education** propose un hébergement **externe**.
* Mme BONOMO souhaite une **analyse comparative** des deux hébergements entre autre concernant le **coût en temps et en ressources** des solutions
* Aujourd’hui, l’administration de l'EPHEC d’Hyperplanning est sécurisée par un **Active Directory interne**. Est-ce toujours possible en hébergement externe ?

#### Étude critique de la solution actuelle
* Evaluer la structure actuelle de la gestion informatique de la gestion administrative des horaires.
* Comparer avec d’autres outils ou méthodes de gestion des horaires qui auraient été possibles et meilleures.

#### Génération des horaires par IA
* Les horaires sont aujourd'hui réalisés *à la main* par les horairistes.
* Il pourrait être intéressant de mettre en place une **IA générative** qui aurait pour modèle la création de ces horaires afin de proposer une première solution via un **cadre** complet des **lignes du temps** en entrée
* Ce point n'est pas du tout prioritaire et ne rentre pas dans le cadre de ce TFE



