# Problématique et Contexte

## Contexte du projet

La Haute École EPHEC est une institution d'enseignement supérieur qui comprend quatre **secteurs** académiques ayant leur propre historique et méthode de fonctionnement. Chacun de ces secteurs est réparti en différents **départements** qui vont gérer, en général, un même bachelier et sont répartis sur quatres **implantations** différentes.  
  
La gestion administrative de l'EPHEC repose sur un logiciel interne propriétaire, **StiNet**, qui centralise les données. Celui-ci a sa base de données synchronisée sur une base de données Microsoft **Azure** via une **base de données intermédiaire**, elle aussi propriétaire, qui va permettre de régulièrement synchroniser les données entre les deux plateformes.

L'organisation des **horaires** de l'EPHEC est gérée via le logiciel **Hyperplanning**, de l'entreprise **Index Education**, et est hébergée en interne à l'EPHEC sur trois applications : une pour l'**année actuelle**, une pour l'**année écoulée** et une de **test**. Les données y sont exportées depuis StiNet et servent de base brute aux **horairistes** de l'EPHEC qui sont responsables de la construction desdits horaires. Le pôle développement de l'EPHEC travaille actuellement sur une réforme de ce système administratif et cherche à faciliter au maximum le travail des horairistes.

## Problématique et Enjeux

La construction et la modification d'un horaire académique dans une institution avec autant d'envergure que l'EPHEC est une tâche complexe et dense qu'il est nécessaire de faciliter le plus possible via de l'automatisation administrative. La problématique est alors d'analyser les difficultés du processus actuel :  
* Les professeurs n'ont pas d'autonomie vis-à-vis de la création de leur horaire autre qu'un commentaire qu'ils peuvent laisser. C'est alors aux horairistes de traiter ces données brutes. De plus, suite à un changement des directives de la Co-Fédération Wallonie-Bruxelles, celles-ci vont demander aux établissements une plus grande souplesse dans l'organisation des horaires.
* La synchronisation indirecte entre StiNet, Azure et Hyperplanning augmente la complexité technique et le risque d'erreur.
* Les applications d'Hyperplanning sont actuellement hébergées en interne par l'EPHEC. Or, Index Education propose un hébergement externe du serveur. L'EPHEC ne s'est, pour le moment, pas intéressée à cette situation.
* L'EPHEC n'est pas un établissement figé. Des professeurs quittent l'institution tandis que d'autres arrivent. Les activités académiques peuvent être modifiées. Des groupes classes peuvent être créés et dissous. Des activités académiques peuvent être remodelés. Des salles peuvent ouvrir ou fermer.
  
À chacune de ces problématiques répond un enjeu. L'ensemble de ceux-ci servira de fil rouge tout au long de ce Travail de Fin d'Études afin d'en définir les objectifs et les contraintes du projet. Ces enjeux sont alors les suivants : 
* La charge de travail des horairistes doit être limiter à ce qui nécessite une manipulation propre. Tout ce qui peut être automatisée devrait l'être.
* Les professeurs doivent être en maîtrise de la planification de leurs activités pédagogique pour chaque année académique.
* Toute modification du système administratif actuel de l'EPHEC doit être testée pour fonctionner correctement avec l'infrastructure actuelle. Il est nécessaire d'éviter le plus possible des dépendances inutiles qui pourraient empêcher la bonne maintenance de l'infrastructure de l'EPHEC.
* Toute possibilité doit être analysée. Il est donc intéressant d'évaluer la pertinence d'un hébergement externe d'Hyperplanning par Index Education dans son contexte d'utilisation actuelle par l'EPHEC.
* Comme la situation n'est jamais figée, il est important de trouver une solution la plus adaptable au plus d'alternatives possibles.

## Objectifs généraux du projet

Ce Travail de Fin d'Études vise à aider l'équipe de développement de l'EPHEC à avoir une meilleure cohérence de l'enchaînement des activités pédagogiques au travers des horaires. La complexité va donc augmenter mais doit être atténuée pour les horairistes par les processus informatiques mis en place. Dans cette optique, voici les objectifs généraux de ce projet :  
  
1. Mettre en place une interface qui permet aux professeurs de fournir aux horairistes, pour l'année académique suivante et chacune de leurs activités d'apprentissage, une répartition structurée du nombre d'heures dont ils ont besoin pour chaque sous-activité, et ce pour chaque semaine académique. Le professeur devra ainsi diviser ses activités d'apprentissage en **sous-activités** en fonction de besoins matériels spécifiques qui devront être décrits à destination des horairistes. Pour plus de facilité, cette organisation sera désormais nommé **ligne du temps**. 
  
2. Assurer l’intégration technique du module à l'infrastructure existante de l’EPHEC pour garantir au minimum le fonctionnement fiable de celle-ci. Les nouvelles données doivent donc être intégrées à StiNet, adaptées à la base de données intermédiaire, synchronisées avec le serveur Azure et exportées vers Hyperplanning afin de permettre aux horairistes de récupérer l'ensemble des lignes du temps sous un format utilisable.  
  
3. Adapter l'outil pour permettre aux professeurs de modifier leur ligne du temps. Ces modifications doivent s'intégrer à l'infrastructure actuelle de l'EPHEC et être notifiées aux horairistes afin qu'ils puissent adapter ces changements au cas où l'élaboration des horaires aurait déjà commencé.  
  
4. Réaliser une analyse comparative de l’hébergement interne, par l'EPHEC, ou externe, par Index Education, du serveur d'Hyperplanning. Cette comparaison devra présenter les avantages et inconvénients des deux possibilités, leurs coûts en ressources, que ce soit en temps ou en matériel, leurs processus de sécurité et la compatibilité de l'hébergement externe avec l'utilisation actuelle d'Hyperplanning au sein de l'EPHEC. Une telle analyse doit être corroborée par le test de l'hébergement externe d'Hyperplanning en y mettant en place une infrastructure de test proche de celle hébergée en interne par l'EPHEC.  
  
5. Critiquer la solution actuelle de la gestion administrative des horaires par l'EPHEC. Cette étude a pour but d'analyser les qualités et les défauts de l'infrastructure actuelle afin de pouvoir, à terme, proposer des pistes d'amélioration et de réflexion pour le système global.  
  
<img width="828" height="356" alt="Première maquette de ligne du temps" src="https://github.com/user-attachments/assets/4d425fd9-b23c-4d76-938b-de92daabe129" />
