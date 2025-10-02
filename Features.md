# Identification des fonctionnalités
  
Pour plus d'explications concernant la méthodologie utilisée pour l'identification des fonctionnalités de ce Travail de Fin d'Études, le lecteur est invité à lire le chapitre dédié à la [méthodologie de gestion des tâches](https://github.com/Nini1551/T307-TFE-Pronote-Campus/wiki/Methodology#pr%C3%A9sentation-de-la-m%C3%A9thodologie-de-gestion-de-t%C3%A2ches).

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
  * Mme BONOMO recherche des pistes d'amélioration qui devront être argumentées afin de pouvoir être défendues.

## Epic Stories du projet

Chaque objectif du projet est traduit ici en **Epic Stories** numérotées. Ces Epics sont classées par **priorité** décroissante et sont affublés d'une **estimation** en heures de travail et de **critères d'acceptation**. Un Travail de Fin d'Etudes dans le Bachelier en Technologies de l'Informatique vaut 16 crédits ECTS. L'EPHEC estimant un crédit ECTS à 25 heures de travail, il y a donc 400 heures à répartir sur les différentes Epic Stories.

### Epic 1 – Encodage des lignes du temps
  
En tant que professeur, je souhaite disposer d'une interface qui me permette de répartir mes activités d'apprentissage par sous-activités et par heures par semaine académique pour l'année académique suivante, au même titre qu'une ligne du temps, afin de m'aider à mieux planifier mes différents cours et à plus facilement communiquer mes besoins aux horairistes.  
  
J'estime cette Epic à **XXX** heures de travail.  
  
### Critères d'acceptation
* Les professeurs doivent pouvoir valider, pour chacune de leurs activités académiques, une ligne du temps.
* Une ligne du temps doit signaler quelle activité académique elle définit et le nombre d'heures à répartir.
* Une ligne du temps doit par défaut avoir une sous-activité du même nom que l'activité et avoir toutes ses heures réparties de le plus équitablement possible.
* Pour être valide, une ligne du temps doit avoir : 
  * au moins une sous-activité.
  * l’entièreté des heures attribuées à l'activité académique.
* Les professeurs doivent avoir accès à une interface permettant de proposer une ligne du temps pour chacune de leurs activités académiques.
  * Les lignes du temps permettent de répartir leurs heures attribuées tout au long des semaines de la prochaine année académique.
  * Elles permettent de séparer une activité académique en sous-activités afin de répartir d'éventuels besoins matériels spécifiques, qui seront décrits via un commentaire. Ces sous-activités pourraient être des interrogations de mi-semestre ou encore des travaux pratiques en laboratoire.
  * Certains cours se donnent en même temps à plusieurs classes de départements différents. Ce sont des **cours communs**. Ce cas doit aussi être géré via l'interface de lignes du temps.
  * Pour pouvoir gérer les cas de champ vide, l'interface doit pouvoir proposer une ligne du temps par défaut.

### Epic 2 – Intégration technique à l’infrastructure actuelle de l'EPHEC
  
En tant qu'horairiste, je souhaite recevoir l'ensemble des lignes du temps de l'année académique suivante, c’est-à-dire l'ensemble des lignes du temps des professeurs, au sein de l'outil Hyperplanning afin de pouvoir concevoir plus facilement les horaires de l'année académique suivante.  
  
J'estime cette Epic à **XXX** heures de travail.  
  
### Critères d'acceptation
* L'ensemble des lignes du temps doit être intégré au système actuel de l'EPHEC et exporté sur Hyperplanning afin de pouvoir être utilisé par les horairistes.
  * Le système de lignes du temps doit être intégré à l'infrastructure de l'EPHEC sans créer de dysfonctionnement sur d'autres modules.
  * Une fois le délai académique passé, les horairistes doivent recevoir l'ensemble des lignes du temps directement sur Hyperplanning pour l'entièreté des activités académiques de l'EPHEC.

### Epic 3 – Modification et suivi des lignes du temps

En tant que professeur, je souhaite, en cas d'erreur ou de changements imprévus, modifier les lignes du temps de mes différentes activités académiques afin que les horairistes en soient notifiés et puissent corriger les horaires pour que ceux-ci répondent à mes nouvelles demandes.  
  
J'estime cette Epic à **XXX** heures de travail.  
  
### Critères d'acceptation
* Les lignes du temps doivent pouvoir être modifiées par les professeurs. Tout changement doit se répercuter sur l'intégration administrative du module.
  * S'il est encore dans les délais académiques, le professeur doit pouvoir modifier lui-même ces lignes du temps, tout en gardant un historique des modifications de ces lignes du temps.
  * Sinon, le professeur doit passer par son directeur de département, qui devra modifier ces lignes du temps via ses accès propres.
  * Ces modifications hors délais doivent être prises en compte par les horairistes.

### Epic 4 – Analyse comparative des modes d’hébergement d’Hyperplanning
  
En tant qu'administrateur technique, je souhaite recevoir une étude comparative pour l'hébergement du serveur d'Hyperplanning entre la situation actuelle, l'hébergement interne du serveur, par l'EPHEC et l'hébergement externe par Index Education, l'éditeur de l'outil, afin de pouvoir défendre une position en termes de coût en ressources, de sécurité et de compatibilité avec la situation actuelle dans le cadre d’un éventuel changement.  
  
J'estime cette Epic à **XXX** heures de travail.  
  
### Critères d'acceptation
* Une étude comparative des solutions d'hébergement du serveur Hyperplanning doit être proposée à Mme BONOMO. La comparaison doit être faite entre la solution actuelle d'hébergement interne, par l'EPHEC, et l'hébergement externe, par Index Éducation.
  * L'étude doit comparer les différentes solutions par leurs coûts respectifs au niveau budgétaire et matériel, leur gestion de la sécurité et l'adaptabilité par rapport à la situation actuelle.
  * Une machine virtuelle de test doit être mise en place afin de simuler l'hébergement externe d'un serveur Hyperplanning.

### Epic 5 – Étude critique de la situation actuelle

En tant qu'administrateur technique, je souhaite recevoir une analyse critique de la situation actuelle de la gestion et de la mise en place des horaires au sein de l'EPHEC afin d'identifier ses avantages et ses inconvénients et de prévoir d'éventuelles pistes futures.  
  
J'estime cette Epic à **XXX** heures de travail.  
  
### Critères d'acceptation
* Une critique de la gestion des horaires de l'EPHEC doit être présentée à Mme BONOMO.
  * Elle doit proposer un descriptif des processus d'intégration des horaires au sein de l'infrastructure.
  * Les différents choix technologiques doivent être critiqués. Des alternatives doivent être recherchées et critiquées à leur tour.
  * Mme BONOMO recherche des pistes d'amélioration qui devront être argumentées afin de pouvoir être défendues.
