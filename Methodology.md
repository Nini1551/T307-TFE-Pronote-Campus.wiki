# Méthodologie : organisation du travail

## Type de gestion de projet envisagée

### Présentation de la méthodologie envisagée
  
La principale méthode de gestion de projet vue au sein du bachelier en Technologies de l'Informatique est la méthode **Agile**. Contrairement aux autres méthodes antérieures dites *en cascade* qui sont basées sur de la surplanification et de la livraison en bloc, elle privilégie d'autres valeurs fondatrices : 
* Les individus doivent interagir le plus possible.
* Il faut privilégier la livraison de logiciels opérationnels plutôt qu'une documentation exhaustive.
* Le **client**, ou **product owner**, fait partie de l'évolution du projet et doit être actif à la réalisation de celui-ci.
* Un changement peut arriver à tout moment du développement et l'équipe doit s'adapter à celui-ci.

### Adaptation au cadre du Travail de Fin d'ETUDES
  
Dans le cadre de ce Travail de Fin d'Etudes, certains points ne peuvent s'appliquer ce qui empêche la mise en place *stricto sensu* d'une méthodologie Agile. Les voici : 
* Le travail est individuel. il n'est pas question ici du travail commun d'un équipe de développeurs.
* Le travail est fortement analytique. Il demande beaucoup de temps afin d'analyser les besoins et contraintes du client afin de pouvoir commencer les livraisons successives. A celles-ci s'ajoutent des documents qui doivent être rendus : le **cahier des charges**, l'**analyse du projet** et le **rapport académique**
* Le travail a des contraintes académiques. Que ce soit les échéances académiques, mais le travail doit aussi répondre à un ensemble de critères tout en étant suivi par au moins deux acteurs majeurs : ma **cliente**, ou **promotrice**, Céline BONOMO et mon **rapporteur académique**, Pierre-Yves GOUSENBOURGER.  

### Application concrète de la méthodologie
  
Je souhaite alors proposer certaines **adaptations à la méthodologie Agile** :
* Les itérations courtes seraient alignées à mes rendez-vous académiques et s'organiseraient ainsi : 
  * Une répartition en **sprints**, autre terme pour les itérations successives, qui serait présenter toutes les deux semaines, le mardi, à mon rapporteur académique. Cette étape pourrait être appelé **sprint review**.
  * Ces sprints seraient organisés via des réunions hebdomadaires, tous les mardis ou jeudis ou mardis, avec ma cliente se ferait ainsi : 
    * La première semaine servira à faire un compte-rendu du sprint précédent, ce qui est appelé **sprint retrospective**, et prévoir le suivant, ce qui est appelé **sprint planning**.
    * La seconde semaine permettra de faire un suivi de l'évolution du projet ainsi que de pouvoir faire mine de changements si nécessaires.
    * Ce suivi pourra aussi se faire de manière plus légère via des communications courtes, quasi quotidiennes, avec la cliente. Ce genre de réunion se nomment **daily meeting**.
* Les livrables incrémentaux ne devront pas nécessairement être des livrables purement logiciels mais pourraient aussi être des rapports intermédiaires ou des documents issus des contraintes académiques.
* Ce Travail de Fin d'Etudes s'imbriquant à une infrastructure préexistante et lourde, il faudra sans doute faire preuve de flexibilité. Plusieurs sprints seront ainsi surement ralentis par de l'intégration ou des contraintes pour le moment inconnus qui devront passer par de l'analyse de la situation afin d'amener à une solution viable.  
  
Cette manière de faire s'approche de la manière de fonctionner **Scrum** qui descend directement de la méthode Agile et qui permet de s'organiser entre équipe et de  gérer un ensemble de travaux individuels en un travail commun. Ce de cette méthode que sont tirés les **sprints**, les **sprints planning**, les **daily meetings**, les **sprints review** et les **sprints retrospectives**.

<img width="596" height="551" alt="Organisation d'un sprint" src="https://wac-cdn.atlassian.com/dam/jcr:14abbbfb-5870-4c24-8b26-c5a56b25de59/scrum_process_atlassian.svg?cdnVersion=2987" />  

### Présentation de la méthodologie de gestion de tâches

Afin de préparer au mieux la définition des différentes fonctionnalités de ce projet, il sera utilisé ici la méthode, issue de la méthodologie dite **Agile**, vue au sein du bachelier en Technologies de l'Informatique : **Kanban**. De cette manière chaque besoin de la cliebte sera traduit en **Epic Story**. Ces Epics sont des thèmes globaux de fonctionnalités qui permettent de rassembler les **Users Stories**. Celles-ci, aussi raccourcies en **US**, sont une représentation de chaque fonctionnalité du projet et sont nommées via le format très spécifique suivant : 
* *En tant que [**rôle**] je souhaite [**action**] afin de [**objectif**]*.  
  
Pour faciliter le plus possible ma communication avec la cliente, Céline, ainsi que le développement du projet chaque US sera corroborer de plusieurs paramètres : 
* l'**Epic** à laquelle l'US appartient.
* Les **critères d'acceptation** qui définissent les caractéristiques minimum de validation de l'US.
* Les **cas d'utilisation** qui donnent un exemple concret d'application de la fonctionnalité.
* La **priorité** qui sera définie par la position de l'US dans la liste. Les US seront triées par ordre décroissant de priorité.
* L'**estimation de complexité** qui sera donné sous forme de **story points**. Il s'agit de points arbitraires donnés par une équipe, ici moi-même, afin de pouvoir identifier au mieux à terme la difficulté et le temps de réalisation des différentes US.

Pour ce faire, il faut passer par un **gestionnaire de tâches**. Il s'agit d'un outil qui permet de générer les US du projet, de les classer par priorité ou encore par Epics et de modifier le statut de chacune d'entre-elles. Chaque US va, en effet passer par plusieurs statuts qui traduisent chacun un moment de son évolution : 

* le **Backlog** reprend l'ensemble des idées, réalistes ou non, proposées au sein du projet.
* Une US **Ready** signifie que celle-ci a été validée par la cliente et qu'elle peut être démarrée. Cette validation se fait lors d'un **sprint planning**.
* Une US **In Progress** signifie qu'elle est en train d'être travaillé. Puisqu'il n'a, dans ce projet, qu'un seul développeur, il ne peut y avoir qu'une seule US à la fois dans cette catégorie.
* Une US **In Review** est considéré par son développeur comme terminé et doit être validée par la cliente lors d'un **sprint review**. Si ce n'est pas le cas, l'US est considéré de nouveau comme prête.
* Une US **Done** est considéré comme terminée et fonctionnelle.

## Première itération fonctionnelle (Minimum Viable Product)

Le **Minimum Viable Product**, ou **MVP**, représente la première itération fonctionnelle d'un projet. Il reprend l'ensemble des besoins prioritaires de la cliente, dans ce cas-ci Céline BONOMO, et garantit l'approbation de celle-ci. Ces fonctionnalités prioritaires peuvent être corroborée avec d'autres idées ou fonctionnalités bonus. Celles-ci ne seront pas reprises dans la liste suivante : 
  
* Les professeurs doivent avoir accès à une interface permettant de proposer une ligne du temps pour chacune de leurs activités académiques.
  * Les lignes du temps permettent de répartir leurs heures attribuées tout au long des semaines de la prochaine année académique.
  * Elles permettent de séparer une activité académique en sous-activité afin de répartir d'éventuels besoins matériels spécifiques qui seront décrits via un commentaire. Ces sous-activités pourraient être des interrogations de mi-semestre ou encore des travaux pratiques en laboratoires.
  * Certains cours se donnent en même temps à plusieurs classes de départements différents. Ce sont des **cours communs**. Ce cas doit aussi être géré via l'interface de lignes du temps.
  * Pour pouvoir gérer en cas de champ vide, l'interface doit pouvoir proposer une ligne du temps par défaut.
* L'ensemble des lignes du temps doit être intégré au système actuel de l'EPHEC et exporté sur Hyperplanning afin de pouvoir être utilisé par les horairistes.
  * Le système de lignes du temps doit être intégré à l'infrastructure de l'EPHEC sans créer de disfonctionnement sur d'autres modules.
  * Une fois le délai académique passé, les horairistes doivent recevoir l'ensemble des lignes du temps directement sur Hyperplanning pour l'entièreté des activités académiques de l'EPHEC.
* Ces lignes du temps doivent pouvoir être modifiées par les professeurs. Tout changement doit se répercuter sur l'intégration administrative du module.
  * Si le professeur est encore dans le délai académique, alors il doit pouvoir modifier de lui-même ces lignes du temps tout en gardant un historique des modifications de ces lignes du temps.
  * Sinon, le professeur doit passer par son directeur de département qui devra modifier ces lignes du temps via ses accès propres.
  * Ces modifications hors-délais doivent être prises en compte par les horairistes.
* Une étude comparative des solutions d'hébergement du serveur Hyperplanning doit être proposé à Céline. La comparaison doit être faite entre la solution actuelle d'hébergement interne, par l'EPHEC, ou d'hébergement externe, par Index Éducation.
  * L'étude doit comparer les différentes solutions par leurs coûts respectifs au niveau budgétaire et matériel, leur gestion de la sécurité et l'adaptabilité par rapport à la situation actuelle.
  * Une machine virtuelle de test doit être mis en place afin de simuler l'hébergement externe d'un serveur Hyperplanning.
* Une critique de la gestion des horaires de l'EPHEC doit être présentée à Céline.
  * Il doit proposer un descriptif des processus d'intégration des horaires au sein de l'infrastructure.
  * Les différents choix technologiques doivent être critiqués. Des alternatives doivent être recherchées et critiques à leur tour.
  * Céline recherche enfin des pistes d'améliorations qui devront être argumentées afin de pouvoir être défendues.

## Versions successives intermédiaires
  
Afin d'arriver à un résultat probant, il est indispensable de séparer ce Travail de Fin d'Etudes en une suite d'échéances intermédiaires. Comme convenu, la période totale de la réalisation du projet, qui s'étend jusqu'au 5 janvier 2026, est subdivisée en **sprints** de deux semaines.  
  
Le travail étant fortement analytique, il peut être difficile de proposer des livrables récurrents. C'est pour cette raison que, en plus des livrables, certains objectifs seront des points théoriques moins cadrés.  
  
### Sprint 1 (30/09 - 14/10)

Ce **premier sprint** se concentre sur la prise en main et la **découverte des différents outils** que ce soit pour l'**interface Web** et l'**infrastructure des données de l'EPHEC** ou le logiciel **Hyperplanning**. En même temps, il introduit aussi la question de l'**hébergement du serveur d'Hyperplanning** en se renseignant sur la solution d'**hébergement cloud externe** par **Index Éducation*.

## Outils de suivi

### Gestionnaire de versions - GitHub

Un **gestionnaire de versions** permet d'archiver les différentes versions d'un ensemble de fichiers. Dans le milieu de l'informatique, il permet, entre autre, d'héberger et d'archiver le code source des différents logiciels et projet de l'auteur. Un tel outil permet en autre le retour en arrière en cas de problème et garantit une copie en ligne du projet en cas de perte de données. Pour ce Travail de Fin d'Etudes, l'ensemble des fichiers du projet sera hébergé via le gestionnaire de versions **GitHub** sur un répertoire dédié  
  
**Lien** : [T307-TFE-Pronote-Campus](https://github.com/Nini1551/T307-TFE-Pronote-Campus).

### Documentation de l'évolution du projet
 
Dans le cadre d'un Travail de Fin d'Etudes individuel, il est très facile d'oublier des informations et de perdre des données pourtant cruciales. Afin d'éviter cette situation, il est préférable de passer par un système de **documentation de l'évolution du projet**. Pour ce faire j'ai décidé de passer par un **Wiki GitHub** dédié directement lié au répertoire du projet. Celui-ci permet de réaliser des pages au format d'affichage simple **Markdown**, de générer une table des matières et garder chaque version des pages générées même après modification. Dans ce Wiki, seront archivés les comptes-rendus de chaque réunion du projet, les différentes analyses nécessaires aux contraintes académiques ainsi que celles demandées par la cliente du projet et d'autres pages diverses qui faciliterait l'organisation du Travail de fin d'études.  
  
**Lien** : [Wiki - T307-TFE-Pronote-Campus](https://github.com/Nini1551/T307-TFE-Pronote-Campus/wiki). 

### Gestionnaire des tâches   

Pour ce Travail de Fin d'Etudes, j'ai décidé d'utiliser **GitHub Project**. Directement issue de la suite applicative **GitHub**, ce logiciel me permet de lier mes User Stories directement à mes envois de code sur le répertoire dédié. Ces envois de code sont appelés **commits**. Il est donc plus facile de passer par cet outil qui permet directement d'accéder à un modèle tiré de la méthodologie Kanban.
  
**Lien** : [TFE - ProNote Campus](https://github.com/users/Nini1551/projects/16/views/1)

### Time tracker

Un **time tracker** permet d'enregistrer le temps passé sur chaque tâche ou activité d'un projet. Ce genre d'outil fournit des éléments statistiques utiles pour s'auto-évaluer vis-à-vis de différentes tâches et justifier le temps de travail abattu devant les personnes responsables. Pour ce faire, j'ai décidé d'utiliser pour ce projet **Clockify** qui me permet facilement d'enregistrer en ligne le temps passé sur les différentes tâches du Travail de Fin d'Etudes. L'outil me permet aussi de classer ces tâches par projets et par activités dans ce projet.  
  
**Lien** : J'utilise un espace de travail personnel et je ne souhaite pas afficher l'entièreté de la répartition de mes activités. Pour tout de même justifier le temps de travail, je déposerai une capture d'écran récapitulative du temps de travail spécifiquement pour le Travail de Fin d'Etudes à plusieurs moments clés du projet.

## Planning récapitulatif du Travail de Fin d'Etudes

J'ai l'ambition de défendre ce Travail de Fin d'Etudes durant la session de janvier. Seront dés lors repris dans ce tableau récapitulatif les échéances académiques, dont le calendrier est placé ci-joint, ainsi que les différentes échéances convenus avec la cliente du projet ou le rapporteur et les différentes réunions et moment important qui ont pu avoir lieu. Ce planning sera tenu à jour et corroboré au fur et à mesure de l'avancement du projet.  
  
| Date      | Échéance | Commentaires | 
|-----------|----------|--------------|
| 18/09     | Présentation du sujet | avec Céline BONOMO |
| **19/09** | **Soumission du sujet** | Fait dans les temps |
| 25/09     | Evaluation des besoins et des livrables du projet | avec Céline BONOMO |
| **30/09** | **Pitch des sujets** | |
| 30/09     | Relecture du cahier des charges | avec M. GOUSENBOURGER |
| **03/10** | **Soumissions du cahier des charges** | |
| **18/11** | **Evaluation du sujet du CDC** | |
| **25/11** | **Soumission de l'analyse** | |
| **09/12** | **Evaluation de l'analyse** | |
| **10/12** | **Soumission du titre final** | |
| **12/12** | **Relecture du rapport par le rapporteur** | |
| **05/01 (11h-11h30)** | **Dépôt du rapport** | |
| **XX/01** | **Défense à blanc** | A définir avec le rapporteur |
| **XX/01** | **Défense finale** | Fin janvier |


<img width="977" height="548" alt="image" src="https://github.com/user-attachments/assets/c9b43111-7156-4320-8f5f-25ed65ab358c" />
