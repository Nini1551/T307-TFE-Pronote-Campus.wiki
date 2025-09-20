# Problématique et Contexte

## Contexte du projet

L’EPHEC utilise actuellement l’outil Hyperplanning pour la gestion des horaires, alimenté par des données issues de StiNet, le logiciel de gestion administative de l'école, et synchronisées via une base intermédiaire vers Azure. Ce processus demande beaucoup de travail manuel de la part des horairistes et engendre une complexité dans la coordination.

## Problématique et Enjeux

L’objectif de ce TFE est de faciliter le travail des horairistes grâce à la mise en place d’un système de lignes du temps que chaque professeur pourra encoder, pour chaque semaine de la prochaine année académique, le nombre d'heures qu'il a besoin ; diviser ses heures en plusieurs sous-activités et commenter ces sous-activités afin d'indiquer les diverses contraintes et besoins de celles comme le besoin d'un local particulier ou du matériel spécifique. Ces lignes du temps doivent ensuite être intégrées le plus automatiquement possible avec StiNet,  synchronisées vers Azure et exportée vers Hyperplanning.

Index Education, la suite applicative d'Hyperplanning, propose de gérer l'hébergement de manière externe. Pour le moment, l'EPHEC utilise un hébergement en interne sur 3 serveurs : un pour l'année actuelle, un pour l'année précédente et un de test. Il est demandé de comparer ces 2 solutions et tester l'hébergement interne proposé par Index Education que ce soit au niveau sécurité, liberté d'utilisation ou encore coût, que ce soit en temps ou en ressources.

## Objectifs généraux du projet

Les résultats attendus sont :
* Une interface permettant l'encodage et la modification des lignes du temps
* Une synchronisation automatisée des données avec StiNet et Azure.
* Un processus d’exportation vers Hyperplanning qui puisse être utilisable par les horairistes.
* Une analyse comparative des solutions d’hébergement d’Hyperplanning.
* Une étude critique de la solution actuelle et des alternatives possibles