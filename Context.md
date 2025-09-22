# Problématique et Contexte

## Contexte du projet

La Haute Ecole EPHEC est une institution d'enseignement supérieur qui comprend quatre **secteurs** académiques ayant leur propre historique et méthode de fonctionnement. Chacun de ces secteurs est réparti en différents **départements** qui vont gérer, en général, un même bachelier et sont répartis sur trois **implantations** différentes.  
  
La gestion administrative de l'EPHEC repose sur un logiciel interne propriétaire, **StiNet**, qui centralise les données. Celui-ci a sa base de données synchronisé sur une base de données Microsoft **Azure** via une **base de données intermédiaire**, elle aussi propriétaire, qui va permettre de régulièrement synchroniser les données entre les deux plateformes.

L'organisation des **horaires** de l'EPHEC est géré via le logiciel **Hyperplanning**, de l'entreprise **Index Education**, et est hébergé en interne à l'EPHEC sur trois serveurs : un pour l'**année actuelle**, un pour l'**année écoulée** et un de **test**. Les données y sont exportés depuis StiNet et servent de base brute aux **horairistes** de l'EPHEC qui sont responsables de la construction des dits horaires. Le pôle développement de l'EPHEC travaille actuellement sur une réforme de ce système administratif et cherche à faciliter au plus le travail des horairistes.

## Problématique et Enjeux

La construction et la modification d'un horaire académique dans une institution avec autant d'envergure que l'EPHEC est une tâche complexe et dense qu'il est nécessaire de faciliter le plus possible le procédé via de l'automatisation administrative. La problématique est alors d'analyser les difficultés du processus actuel :  
* Les horairistes doivent traiter et saisir manuellement les informations afin de construire les horaires.
* Les professeurs n'ont pas d'autonomie vis à vis de la création de leur horaire autre qu'un commentaire qu'ils peuvent laisser. C'est alors aux horairistes de traiter ces données brutes. Il existe un manque de communication directe entre les professeurs et les horairistes.
* La synchronisation indirecte entre StiNet, Azure et Hyperplanning augmente la complexité technique et le risque d'erreur.
* Les serveurs d'Hyperplanning sont actuellement hébergés en interne par l'EPHEC. Or, Index Education proposer un hébergement externe des serveurs. L'EPHEC ne s'est, pour le moment pas intéressé à cette situation.
  
A chacune de ces problématiques répond un enjeu. L'ensemble de ceux-ci servira de fil rouge tout au long de ce Travail de Fin d'Etudes afin d'en définir les objectifs et les contraintes du projet. Ces enjeux sont alors les suivants : 
* La charge de travail des horairistes doit être réduite
* Les professeurs doivent être responsabilisés dans la planification globale de leurs activités pour chaque année académique.
* Toute modification du système administratif actuel de l'EPHEC doit être testé pour fonctionner correctement avec l'infrastructure actuelle. Il est nécessaire d'éviter le plus possible des dépendances inutiles qui pourraient empêcher la bonne maintenance de l'infrastructure de l'EPHEC.
* Toute possibilité doit être analysée. Il est donc intéressant d'évaluer la pertinence d'un hébergement externe d'Hyperplanning par Index Education dans son contexte d'utilisation actuelle par l'EPHEC.

## Objectifs généraux du projet

