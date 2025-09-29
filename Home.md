## Titre provisoire 
**Mise en place d'une gestion de ligne du temps et son intégration au sein de la mise en place de la plateforme Hyperplanning**

## Description du sujet
L’EPHEC utilise actuellement l’outil Hyperplanning pour la gestion des horaires, alimenté par des données issues de StiNet, le logiciel de gestion administrative de l'école, et synchronisées via une base intermédiaire vers Azure. Ce processus demande beaucoup de travail manuel de la part des horairistes et engendre une complexité dans la coordination.

L’objectif de ce TFE est de faciliter le travail des horairistes grâce à la mise en place d’un système de lignes du temps que chaque professeur pourra encoder, pour chaque semaine de la prochaine année académique, le nombre d'heures dont il a besoin ; diviser ses heures en plusieurs sous-activités et commenter ces sous-activités afin d'indiquer les diverses contraintes et besoins de celles-ci, comme le besoin d'un local particulier ou de matériel spécifique. Ces lignes du temps doivent ensuite être intégrées le plus automatiquement possible avec StiNet, synchronisées vers Azure et exportées vers Hyperplanning.

Index Education, la suite applicative d'Hyperplanning, propose de gérer l'hébergement de manière externe. Pour le moment, l'EPHEC utilise un hébergement en interne sur 3 serveurs : un pour l'année actuelle, un pour l'année précédente et un de test. Il est demandé de comparer ces 2 solutions et de tester l'hébergement externe proposé par Index Education, que ce soit au niveau de la sécurité, de la liberté d'utilisation ou encore du coût, en temps comme en ressources.

Les résultats attendus sont :
* Une interface permettant l'encodage et la modification des lignes du temps.
* Une synchronisation automatisée des données avec StiNet et Azure.
* Un processus d’exportation vers Hyperplanning qui puisse être utilisable par les horairistes.
* Une analyse comparative des solutions d’hébergement d’Hyperplanning.
* Une étude critique de la solution actuelle et des alternatives possibles.

## Cas pratique
Le cas pratique consistera en la réalisation d’un composant web permettant aux professeurs d’encoder et de modifier leurs lignes du temps. Ce prototype devra s'intégrer à l’infrastructure existante de l'EPHEC et permettra un export vers Hyperplanning. La démonstration consistera alors en l'ajout d'une ligne du temps à un cadre déjà existant ainsi que la modification d'une ligne du temps afin de pouvoir analyser si les changements se font correctement sur la plateforme Hyperplanning.

## Nom et brève description du client
Ce Travail de Fin d'Études est une production destinée à la haute école EPHEC. Pour plus de simplicité, ma personne de contact, et donc ma cliente, est Céline BONOMO, analyste business pour la haute école. Elle est en charge de l’analyse des procédés administratifs et souhaite faciliter le travail des horairistes, les responsables de la mise en place des horaires, en automatisant au mieux celui-ci.
