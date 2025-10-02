# Méthodologie : Organisation du travail

## Type de gestion de projet envisagée

### Présentation de la méthodologie envisagée
  
La principale méthode de gestion de projet vue au sein du bachelier en Technologies de l'informatique est la méthode **Agile**. Contrairement aux autres méthodes antérieures dites *en cascade*, basées sur de la surplanification et de la livraison en bloc, elle privilégie d'autres valeurs fondatrices : 
* Les individus doivent interagir le plus possible.
* Il faut privilégier la livraison de logiciels opérationnels plutôt qu'une documentation exhaustive.
* Le **client**, ou **product owner**, fait partie de l'évolution du projet et doit être actif dans la réalisation de celui-ci.
* Un changement peut arriver à tout moment du développement et l'équipe doit s'adapter à celui-ci.

### Adaptation au cadre du Travail de Fin d'Études
  
Dans le cadre de ce Travail de Fin d'Études, certains points ne peuvent s'appliquer, ce qui empêche la mise en place *stricto sensu* d'une méthodologie Agile. Les voici : 
* Le travail est individuel. Il n'est pas question ici du travail commun d'une équipe de développeurs.
* Le travail est fortement analytique. Il demande beaucoup de temps afin d'analyser les besoins et contraintes du client pour pouvoir commencer les livraisons successives. À celles-ci s'ajoutent des documents qui doivent être rendus : le **cahier des charges**, l'**analyse du projet** et le **rapport académique**.
* Le travail a des contraintes académiques : qu'il s'agisse des échéances académiques ; le travail doit aussi répondre à un ensemble de critères, tout en étant suivi par au moins deux acteurs majeurs : ma **cliente**, ou **promotrice**, Céline BONOMO, et mon **rapporteur académique**, Pierre-Yves GOUSENBOURGER.  

### Application concrète de la méthodologie
  
Je souhaite alors proposer certaines **adaptations à la méthodologie Agile** :
* Les itérations courtes seraient alignées à mes rendez-vous académiques et s'organiseraient ainsi : 
  * Une répartition en **sprints** (autre terme pour les itérations successives) qui seraient présentés toutes les deux semaines, le mardi, à mon rapporteur académique. Cette étape pourrait être appelée **sprint review**.
  * Ces sprints seraient organisés via des réunions hebdomadaires, les mardis ou jeudis, avec ma cliente ; elles se feraient ainsi : 
    * La première semaine servira à faire un compte rendu du sprint précédent, ce qui est appelé **sprint retrospective**, et à prévoir le suivant, ce qui est appelé **sprint planning**.
    * La seconde semaine permettra de faire un suivi de l'évolution du projet ainsi que de pouvoir effectuer des changements si nécessaire.
    * Ce suivi pourra aussi se faire de manière plus légère via des communications courtes, quasi quotidiennes, avec la cliente. Ce genre de réunion se nomme **daily meeting**.
* Les livrables incrémentaux ne devront pas nécessairement être des livrables purement logiciels, mais pourraient aussi être des rapports intermédiaires ou des documents issus des contraintes académiques.
* Ce Travail de Fin d'Études s'imbriquant dans une infrastructure préexistante et lourde, il faudra sans doute faire preuve de flexibilité. Plusieurs sprints seront ainsi sûrement ralentis par de l'intégration ou des contraintes pour le moment inconnues, qui devront passer par de l'analyse de la situation afin d'amener à une solution viable.  
  
Cette manière de faire s'approche de la manière de fonctionner **Scrum**, qui descend directement de la méthode Agile et qui permet de s'organiser entre équipes et de gérer un ensemble de travaux individuels en un travail commun. C'est de cette méthode que sont tirés les **sprints**, les **sprint planning**, les **daily meetings**, les **sprint reviews** et les **sprint retrospectives**.

<img width="596" height="551" alt="Organisation d'un sprint" src="https://wac-cdn.atlassian.com/dam/jcr:14abbbfb-5870-4c24-8b26-c5a56b25de59/scrum_process_atlassian.svg?cdnVersion=2987" />  

### Présentation de la méthodologie de gestion de tâches

Afin de préparer au mieux la définition des différentes fonctionnalités de ce projet, il sera utilisé ici la méthode, issue de la méthodologie dite **Agile**, vue au sein du bachelier en Technologies de l'informatique : **Kanban**. De cette manière, chaque besoin de la cliente sera traduit en **Epic Story**. Ces Epics sont des thèmes globaux de fonctionnalités qui permettent de rassembler les **User Stories**. Celles-ci, aussi abrégées en **US**, sont une représentation de chaque fonctionnalité du projet et sont nommées via le format très spécifique suivant : 
* *En tant que [**rôle**], je souhaite [**action**] afin de [**objectif**]*.  
  
Pour faciliter le plus possible ma communication avec la cliente, Mme BONOMO, ainsi que le développement du projet, chaque US sera corroborée par plusieurs paramètres : 
* l'**Epic** à laquelle l'US appartient ;
* les **critères d'acceptation** qui définissent les caractéristiques minimales de validation de l'US ;
* les **cas d'utilisation** qui donnent un exemple concret d'application de la fonctionnalité ;
* la **priorité**, qui sera définie par la position de l'US dans la liste. Les US seront triées par ordre décroissant de priorité ;
* l'**estimation de complexité**, qui sera donnée sous forme de **story points**. Il s'agit de points arbitraires donnés par une équipe (ici, moi-même) afin de pouvoir identifier au mieux, à terme, la difficulté et le temps de réalisation des différentes US.

Pour ce faire, il faut passer par un **gestionnaire de tâches**. Il s'agit d'un outil qui permet de générer les US du projet, de les classer par priorité ou encore par Epics, et de modifier le statut de chacune d'entre elles. Chaque US va, en effet, passer par plusieurs statuts qui traduisent chacun un moment de son évolution : 

* le **Backlog** reprend l'ensemble des idées, réalistes ou non, proposées au sein du projet ;
* une US **Ready** signifie que celle-ci a été validée par la cliente et qu'elle peut être démarrée. Cette validation se fait lors d'un **sprint planning** ;
* une US **In Progress** signifie qu'elle est en train d'être travaillée. Puisqu'il n'y a, dans ce projet, qu'un seul développeur, il ne peut y avoir qu'une seule US à la fois dans cette catégorie ;
* une US **In Review** est considérée par son développeur comme terminée et doit être validée par la cliente lors d'un **sprint review**. Si ce n'est pas le cas, l'US est considérée de nouveau comme prête ;
* une US **Done** est considérée comme terminée et fonctionnelle.

## Première itération fonctionnelle (Minimum Viable Product)

Le **Minimum Viable Product**, ou **MVP**, représente la première itération fonctionnelle d'un projet. Il reprend l'ensemble des besoins prioritaires de la cliente, dans ce cas-ci Céline BONOMO, et garantit l'approbation de celle-ci. Ces fonctionnalités prioritaires peuvent être corroborées avec d'autres idées ou fonctionnalités bonus. Celles-ci ne seront pas reprises dans la liste suivante : 
  
* Les professeurs doivent avoir accès à une interface permettant de proposer une ligne du temps pour chacune de leurs activités académiques.
  * Les lignes du temps permettent de répartir leurs heures attribuées tout au long des semaines de la prochaine année académique.
  * Elles permettent de séparer une activité académique en sous-activités afin de répartir d'éventuels besoins matériels spécifiques, qui seront décrits via un commentaire. Ces sous-activités pourraient être des interrogations de mi-semestre ou encore des travaux pratiques en laboratoire.
  * Certains cours se donnent en même temps à plusieurs classes de départements différents. Ce sont des **cours communs**. Ce cas doit aussi être géré via l'interface de lignes du temps.
  * Pour pouvoir gérer les cas de champ vide, l'interface doit pouvoir proposer une ligne du temps par défaut.
* L'ensemble des lignes du temps doit être intégré au système actuel de l'EPHEC et exporté sur Hyperplanning afin de pouvoir être utilisé par les horairistes.
  * Le système de lignes du temps doit être intégré à l'infrastructure de l'EPHEC sans créer de dysfonctionnement sur d'autres modules.
  * Une fois le délai académique passé, les horairistes doivent recevoir l'ensemble des lignes du temps directement sur Hyperplanning pour l'entièreté des activités académiques de l'EPHEC.
* Ces lignes du temps doivent pouvoir être modifiées par les professeurs. Tout changement doit se répercuter sur l'intégration administrative du module.
  * S'il est encore dans les délais académiques, le professeur doit pouvoir modifier lui-même ces lignes du temps, tout en gardant un historique des modifications de ces lignes du temps.
  * Sinon, le professeur doit passer par son directeur de département, qui devra modifier ces lignes du temps via ses accès propres.
  * Ces modifications hors délais doivent être prises en compte par les horairistes.
* Une étude comparative des solutions d'hébergement du serveur Hyperplanning doit être proposée à Mme BONOMO. La comparaison doit être faite entre la solution actuelle d'hébergement interne, par l'EPHEC, et l'hébergement externe, par Index Éducation.
  * L'étude doit comparer les différentes solutions par leurs coûts respectifs au niveau budgétaire et matériel, leur gestion de la sécurité et l'adaptabilité par rapport à la situation actuelle.
  * Une machine virtuelle de test doit être mise en place afin de simuler l'hébergement externe d'un serveur Hyperplanning.
* Une critique de la gestion des horaires de l'EPHEC doit être présentée à Mme BONOMO.
  * Elle doit proposer un descriptif des processus d'intégration des horaires au sein de l'infrastructure.
  * Les différents choix technologiques doivent être critiqués. Des alternatives doivent être recherchées et critiquées à leur tour.
  * Mme BONOMO recherche enfin des pistes d'amélioration qui devront être argumentées afin de pouvoir être défendues.

## Versions successives intermédiaires
  
Afin d'arriver à un résultat probant, il est indispensable de séparer ce Travail de Fin d'Études en une suite d'échéances intermédiaires. Comme convenu, la période totale de la réalisation du projet, qui s'étend jusqu'au 5 janvier 2026, est subdivisée en **sprints** de deux semaines.  
  
Le travail étant fortement analytique, il peut être difficile de proposer des livrables récurrents. C'est pour cette raison qu'en plus des livrables, certains objectifs seront des points théoriques moins cadrés.  
  
Cette première répartition de ces itérations en **sprints** est une estimation qui se veut **optimiste**. Elle sera certainement soumise à changement et a été prévue pour. Ces changements pourront être reconnus, car ils seront précédés de la date à laquelle la modification a été faite.
  
### Sprint 1 (02/10 - 14/10)

Ce **premier sprint** se concentre sur la prise en main et la **découverte des différents outils**, que ce soit pour l'**interface Web** et l'**infrastructure des données de l'EPHEC** ou le logiciel **Hyperplanning**. En même temps, il introduit aussi la question de l'**hébergement du serveur d'Hyperplanning** en se renseignant sur la solution d'**hébergement cloud externe** par **Index Éducation**.

#### Livrables attendus 
  
* **03/10** : Soumission du cahier des charges du projet
* Une première maquette de l'interface utilisateur d'intégration des lignes du temps doit être proposée.
* Une machine virtuelle doit proposer un serveur Hyperplanning non configuré.
* Un schéma de base de données de l'intégration des lignes du temps doit être produit.
* Les processus qui amènent les lignes du temps de l'interface Web à Hyperplanning doivent être cartographiés et analysés.

### Sprint 2 (14/10 - 28/10)

Ce deuxième sprint se concentre sur la **mise en place de l'interface utilisateur des professeurs** et le **test de celle-ci**. En parallèle, il doit aussi amener à de plus amples recherches concernant le fonctionnement de l'**hébergement d'Hyperplanning par Index Education** et à une première version fonctionnelle du **serveur de test de cette solution**.

#### Livrables attendus

* En local, un professeur doit pouvoir, pour une activité académique, soumettre une ligne du temps qui répond au nombre d'heures dont il dispose pour ce cours. Il doit pouvoir répartir ces heures en sous-activités, qui disposent chacune d'un champ commentaire afin qu'il puisse donner de plus amples informations sur les besoins qu'il a pour cette activité.
* Par défaut, et pour chaque activité, une ligne du temps est constituée d'une sous-activité au nom de l'activité de l'année académique et d'un nombre d'heures également divisé pour chaque semaine de la période active de l'activité académique. En général, une activité académique a, dédiées pour elle seule, 2 heures sur 12 semaines par quadrimestre académique.
* Le serveur simulant l'hébergement d'Hyperplanning doit simuler le plus possible le comportement du serveur actuel de l'EPHEC. 
* Tout ce qui ne fonctionne pas doit être documenté et justifié afin de pouvoir en être discuté.
* Toujours en local, un professeur doit pouvoir modifier sa ligne du temps s'il est dans les délais académiques.
* S'il n'est plus dans les délais académiques, un professeur ne doit plus pouvoir soumettre des modifications sur une ligne du temps. Il doit passer par son directeur de département, qui peut encore soumettre des modifications.

### Sprint 3 (28/10 - 11/11)

Ce troisième sprint se concentre sur l'**intégration de la gestion des lignes du temps à l'infrastructure de l'EPHEC** et l'**envoi de ces données au format demandé par Hyperplanning**. Il doit donc démarrer par la mise en place de l'**interface utilisateur des professeurs sur la plateforme Web de l'EPHEC**.

#### Livrables attendus

* Sur la plateforme Web de l'EPHEC, les professeurs doivent pouvoir soumettre leurs lignes du temps.
* Via un événement qui pourrait être planifié ou déclenché par un administrateur technique, l'entièreté des lignes du temps des activités académiques pour l'année académique suivante doit pouvoir être traitée sur une interface utilisateur Hyperplanning.

### Sprint 4 (11/11 - 25/11)

Ce quatrième sprint se concentre sur l'analyse de la **situation actuelle de la gestion des horaires par l'EPHEC** et sur une **comparaison entre l'hébergement en interne d'un serveur Hyperplanning et le serveur qui en simule un hébergement externe**. Il se termine par la **soumission de l'analyse technique du projet**.

#### Livrables attendus

* **25/11** : Soumission de l'analyse du projet
* La situation actuelle de gestion des horaires par l'EPHEC doit être critiquée avec des arguments vus tout au long des sprints précédents.
* Pour chacune des critiques, au moins une alternative ou une solution doit être proposée et, elle-même, critiquée.
* Après la fin du sprint dédié, le serveur de simulation Hyperplanning doit être corrigé avec les remarques faites par la cliente et l'équipe technique.
* L'analyse comparative des hébergements interne et externe d'Hyperplanning doit reprendre tous les points qui n'ont pas pu être faits sur le serveur de simulation, ainsi que les atouts que ce serveur amène.
* L'analyse comparative doit aussi reprendre un tableau des coûts : en matériel pour la solution d'hébergement interne et en budget pour l'hébergement externe, afin d'aboutir à une recommandation argumentée et justifiée à défendre face à l'EPHEC.

### Sprint 5 (25/11 - 09/12)

Ce cinquième sprint se concentre sur le **test que les fonctionnalités minimales demandées par le client fonctionnent correctement**. Si le temps le permet, il pourrait amener à **l'introduction d'autres demandes non prioritaires faites par la cliente**, comme la **notification des horairistes lors d'une modification faite hors délai par un directeur de département**, la mise en place d'un **environnement de test global pour l'infrastructure de l'EPHEC** ou l'**entraînement d'un modèle d'intelligence artificielle à la création de plusieurs grilles horaires** en fonction des lignes du temps proposées et d'autres contraintes académiques et matérielles issues de l'EPHEC.

#### Livrables attendus

* L'ensemble des fonctionnalités du Minimum Viable Product doit être opérationnel et justifié par une batterie de tests unitaires et de tests d'intégration.

### Sprint 6 (09/12 - 23/12)

Ce sixième sprint se concentre sur la **finalisation du projet** et la **soumission du rapport académique**. Il est présent pour pouvoir **clôturer ce qui ne l'est pas** et justifier le **travail total réalisé tout au long du projet** via un **rapport final** qui devra être présenté en amont au **rapporteur académique**. 

#### Livrables attendus

* **10/12** : Soumission du titre final du projet
* **12/12** : Envoi du rapport final au rapporteur pour relecture

## Outils de suivi

### Gestionnaire de versions - GitHub

Un **gestionnaire de versions** permet d'archiver les différentes versions d'un ensemble de fichiers. Dans le milieu de l'informatique, il permet, entre autres, d'héberger et d'archiver le code source des différents logiciels et projets de l'auteur. Un tel outil permet, entre autres, le retour en arrière en cas de problème et garantit une copie en ligne du projet en cas de perte de données. Pour ce Travail de Fin d'Études, l'ensemble des fichiers du projet sera hébergé via le gestionnaire de versions **GitHub** sur un répertoire dédié.  
  
**Lien** : [T307-TFE-Pronote-Campus](https://github.com/Nini1551/T307-TFE-Pronote-Campus).

### Documentation de l'évolution du projet
 
Dans le cadre d'un Travail de Fin d'Études individuel, il est très facile d'oublier des informations et de perdre des données pourtant cruciales. Afin d'éviter cette situation, il est préférable de passer par un système de **documentation de l'évolution du projet**. Pour ce faire, j'ai décidé de passer par un **Wiki GitHub** dédié, directement lié au répertoire du projet. Celui-ci permet de réaliser des pages au format d'affichage simple **Markdown**, de générer une table des matières et de garder chaque version des pages générées, même après modification. Dans ce Wiki seront archivés les comptes rendus de chaque réunion du projet, les différentes analyses nécessaires aux contraintes académiques ainsi que celles demandées par la cliente du projet, et d'autres pages diverses qui faciliteraient l'organisation du Travail de Fin d'Études.  
  
**Lien** : [Wiki - T307-TFE-Pronote-Campus](https://github.com/Nini1551/T307-TFE-Pronote-Campus/wiki). 

### Gestionnaire des tâches   

Pour ce Travail de Fin d'Études, j'ai décidé d'utiliser **GitHub Project** comme **gestionnaire de tâches**. Directement issu de la suite applicative **GitHub**, ce logiciel me permet de lier mes User Stories directement à mes envois de code sur le répertoire dédié. Ces envois de code sont appelés **commits**. Il est donc plus facile de passer par cet outil, qui permet d'accéder directement à un modèle tiré de la méthodologie Kanban.
  
**Lien** : [TFE - ProNote Campus](https://github.com/users/Nini1551/projects/16/views/1)

### Time tracker

Un **time tracker** permet d'enregistrer le temps passé sur chaque tâche ou activité d'un projet. Ce genre d'outil fournit des éléments statistiques utiles pour s'autoévaluer vis-à-vis de différentes tâches et justifier le temps de travail abattu devant les personnes responsables. Pour ce faire, j'ai décidé d'utiliser pour ce projet **Clockify**, qui me permet facilement d'enregistrer en ligne le temps passé sur les différentes tâches du Travail de Fin d'Études. L'outil me permet aussi de classer ces tâches par projets et par activités dans ce projet.  
  
**Lien** : J'utilise un espace de travail personnel et je ne souhaite pas afficher l'entièreté de la répartition de mes activités. Pour tout de même justifier le temps de travail, je déposerai une capture d'écran récapitulative du temps de travail spécifiquement pour le Travail de Fin d'Études à plusieurs moments clés du projet.

## Planning récapitulatif du Travail de Fin d'Études

J'ai l'ambition de défendre ce Travail de Fin d'Études durant la session de janvier. Seront dès lors reprises dans ce tableau récapitulatif les échéances académiques, dont le calendrier est placé ci-joint, ainsi que les différentes échéances convenues avec la cliente du projet ou le rapporteur, et les différentes réunions et moments importants qui ont pu avoir lieu. Ce planning sera tenu à jour et corroboré au fur et à mesure de l'avancement du projet.  
  
| Date      | Échéance | Commentaires | 
|-----------|----------|--------------|
| 18/09     | Présentation du sujet | avec Céline BONOMO |
| **19/09** | **Soumission du sujet** | Fait dans les temps |
| 25/09     | Évaluation des besoins et des livrables du projet | avec Céline BONOMO |
| **30/09** | **Pitch des sujets** | |
| 01/10     | Relecture du cahier des charges | avec M. GOUSENBOURGER |
| 02/10     | Sprint planning du sprint 1 | avec Céline BONOMO |
| **03/10** | **Soumission du cahier des charges** | |
| 14/10     | Sprint review du sprint 1 | avec M. GOUSENBOURGER |
| 14/10     | Sprint planning du sprint 2 | avec Céline BONOMO |
| 28/10     | Sprint review du sprint 2 | avec M. GOUSENBOURGER |
| 28/10     | Sprint planning du sprint 3 | avec Céline BONOMO |
| 13/11     | Sprint planning du sprint 4 | avec Céline BONOMO |
| 14/11     | Sprint review du sprint 3 | avec M. GOUSENBOURGER |
| **18/11** | **Évaluation du sujet du CDC** | |
| **25/11** | **Soumission de l'analyse** | |
| 25/11     | Sprint review du sprint 4 | avec M. GOUSENBOURGER |
| 25/11     | Sprint planning du sprint 5 | avec Céline BONOMO |
| **09/12** | **Évaluation de l'analyse** | |
| 09/12     | Sprint review du sprint 5 | avec M. GOUSENBOURGER |
| 09/12     | Sprint planning du sprint 6 | avec Céline BONOMO |
| **10/12** | **Soumission du titre final** | |
| **12/12** | **Relecture du rapport par le rapporteur** | |
| 23/12     | Sprint review du sprint 6 | avec M. GOUSENBOURGER |
| **05/01 (11h-11h30)** | **Dépôt du rapport** | |
| **XX/01** | **Défense à blanc** | À définir avec le rapporteur |
| **XX/01** | **Défense finale** | Fin janvier |

<img width="977" height="548" alt="image" src="https://github.com/user-attachments/assets/c9b43111-7156-4320-8f5f-25ed65ab358c" />
