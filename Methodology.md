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
