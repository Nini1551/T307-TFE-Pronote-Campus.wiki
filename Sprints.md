# Description des Sprints

Afin d'arriver à un résultat probant, il est indispensable de séparer ce Travail de Fin d'Études en une suite d'échéances intermédiaires. Comme convenu, la période totale de la réalisation du projet, qui s'étend jusqu'au 5 janvier 2026, est subdivisée en **sprints** de deux semaines.  
  
Le travail étant fortement analytique, il peut être difficile de proposer des livrables récurrents. C'est pour cette raison qu'en plus des livrables, certains objectifs seront des points théoriques moins cadrés.  
  
Cette première répartition de ces itérations en **sprints** est une estimation qui se veut **optimiste**. Elle sera certainement soumise à changement et a été prévue pour. Ces changements pourront être reconnus, car ils seront précédés de la date à laquelle la modification a été faite.
  
## Sprint 1 (02/10 - 14/10)

Ce **premier sprint** se concentre sur la prise en main et la **découverte des différents outils**, que ce soit pour l'**interface Web** et l'**infrastructure des données de l'EPHEC** ou le logiciel **Hyperplanning**. En même temps, il introduit aussi la question de l'**hébergement du serveur d'Hyperplanning** en se renseignant sur la solution d'**hébergement cloud externe** par **Index Éducation**.

### Livrables attendus 
  
* **03/10** : Soumission du cahier des charges du projet
* Une première maquette de l'interface utilisateur d'intégration des lignes du temps doit être proposée.
* Une machine virtuelle doit proposer un serveur Hyperplanning non configuré.
* Un schéma de base de données de l'intégration des lignes du temps doit être produit.
* Les processus qui amènent les lignes du temps de l'interface Web à Hyperplanning doivent être cartographiés et analysés.

## Sprint 2 (14/10 - 28/10)

Ce deuxième sprint se concentre sur la **mise en place de l'interface utilisateur des professeurs** et le **test de celle-ci**. En parallèle, il doit aussi amener à de plus amples recherches concernant le fonctionnement de l'**hébergement d'Hyperplanning par Index Education** et à une première version fonctionnelle du **serveur de test de cette solution**.

### Livrables attendus

* En local, un professeur doit pouvoir, pour une activité académique, soumettre une ligne du temps qui répond au nombre d'heures dont il dispose pour ce cours. Il doit pouvoir répartir ces heures en sous-activités, qui disposent chacune d'un champ commentaire afin qu'il puisse donner de plus amples informations sur les besoins qu'il a pour cette activité.
* Par défaut, et pour chaque activité, une ligne du temps est constituée d'une sous-activité au nom de l'activité de l'année académique et d'un nombre d'heures également divisé pour chaque semaine de la période active de l'activité académique. En général, une activité académique a, dédiées pour elle seule, 2 heures sur 12 semaines par quadrimestre académique.
* Le serveur simulant l'hébergement d'Hyperplanning doit simuler le plus possible le comportement du serveur actuel de l'EPHEC. 
* Tout ce qui ne fonctionne pas doit être documenté et justifié afin de pouvoir en être discuté.
* Toujours en local, un professeur doit pouvoir modifier sa ligne du temps s'il est dans les délais académiques.
* S'il n'est plus dans les délais académiques, un professeur ne doit plus pouvoir soumettre des modifications sur une ligne du temps. Il doit passer par son directeur de département, qui peut encore soumettre des modifications.

## Sprint 3 (28/10 - 11/11)

Ce troisième sprint se concentre sur l'**intégration de la gestion des lignes du temps à l'infrastructure de l'EPHEC** et l'**envoi de ces données au format demandé par Hyperplanning**. Il doit donc démarrer par la mise en place de l'**interface utilisateur des professeurs sur la plateforme Web de l'EPHEC**.

### Livrables attendus

* Sur la plateforme Web de l'EPHEC, les professeurs doivent pouvoir soumettre leurs lignes du temps.
* Via un événement qui pourrait être planifié ou déclenché par un administrateur technique, l'entièreté des lignes du temps des activités académiques pour l'année académique suivante doit pouvoir être traitée sur une interface utilisateur Hyperplanning.

## Sprint 4 (11/11 - 25/11)

Ce quatrième sprint se concentre sur l'analyse de la **situation actuelle de la gestion des horaires par l'EPHEC** et sur une **comparaison entre l'hébergement en interne d'un serveur Hyperplanning et le serveur qui en simule un hébergement externe**. Il se termine par la **soumission de l'analyse technique du projet**.

### Livrables attendus

* **25/11** : Soumission de l'analyse du projet
* La situation actuelle de gestion des horaires par l'EPHEC doit être critiquée avec des arguments vus tout au long des sprints précédents.
* Pour chacune des critiques, au moins une alternative ou une solution doit être proposée et, elle-même, critiquée.
* Après la fin du sprint dédié, le serveur de simulation Hyperplanning doit être corrigé avec les remarques faites par la cliente et l'équipe technique.
* L'analyse comparative des hébergements interne et externe d'Hyperplanning doit reprendre tous les points qui n'ont pas pu être faits sur le serveur de simulation, ainsi que les atouts que ce serveur amène.
* L'analyse comparative doit aussi reprendre un tableau des coûts : en matériel pour la solution d'hébergement interne et en budget pour l'hébergement externe, afin d'aboutir à une recommandation argumentée et justifiée à défendre face à l'EPHEC.

## Sprint 5 (25/11 - 09/12)

Ce cinquième sprint se concentre sur le **test que les fonctionnalités minimales demandées par le client fonctionnent correctement**. Si le temps le permet, il pourrait amener à **l'introduction d'autres demandes non prioritaires faites par la cliente**, comme la **notification des horairistes lors d'une modification faite hors délai par un directeur de département**, la mise en place d'un **environnement de test global pour l'infrastructure de l'EPHEC** ou l'**entraînement d'un modèle d'intelligence artificielle à la création de plusieurs grilles horaires** en fonction des lignes du temps proposées et d'autres contraintes académiques et matérielles issues de l'EPHEC.

### Livrables attendus

* L'ensemble des fonctionnalités du Minimum Viable Product doit être opérationnel et justifié par une batterie de tests unitaires et de tests d'intégration.

## Sprint 6 (09/12 - 23/12)

Ce sixième sprint se concentre sur la **finalisation du projet** et la **soumission du rapport académique**. Il est présent pour pouvoir **clôturer ce qui ne l'est pas** et justifier le **travail total réalisé tout au long du projet** via un **rapport final** qui devra être présenté en amont au **rapporteur académique**. 

### Livrables attendus

* **10/12** : Soumission du titre final du projet
* **12/12** : Envoi du rapport final au rapporteur pour relecture