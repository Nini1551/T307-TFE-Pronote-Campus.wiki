# 17/10/25 : EPHEC - Galilée 
## Présence
* MARSIAT Isabelle -  Directrice du secteur Tech
* DHONDT Alice - Horairiste pour les départements Electro-Mécanique et Automatisation ; Professeur dans les départements Electro-Mécanique et Automatisation
* DELANNOY Hugo - Ancien horairiste pour les départements Electro-Mécanique et Automatisation ; Professeur dans les départements Electro-Mécanique et Automatisation
* CORDIER Jean-Philippe - Professeur dans les départements Electro-Mécanique et Automatisation
* BONOMO Céline - Cliente du TFE ; Business Analyst de l'EPHEC
* HUYBRECHTS Louis - Auteur du TFE

## Questions préparatoires
- Quel est l'historique des lignes du temps dans les départements Electro-Mécanique et Automatisation ?
- Comment les lignes du temps ont modifié la situation ?
- Y a-t-il des retours négatifs ou mitigés de la part des professeurs ? de la direction ? des horairistes ?
- En plus de la maquette présentée, quels pourraient être d'autres besoins pour les horairistes ?

## Compte-Rendu

### Historique des lignes du temps
* Pour faciliter l'intégration d'Hyperplanning au sein de l'infrastructure de l'EPHEC, Jean-Philippe CORDIER et Hugo DELANNOY, appuyés par Isabelle MARSIAT, ont mis en place un outil qui va directement chercher les informations des activités académiques afin de pouvoir faciliter le travail des horairistes.
* Hugo DELANNOY était l'ex-horairiste des départements d'Electromécanique et Automatisation.
* Afin de centraliser toutes les informations, la plateforme [Tech-Tools](https://tech-tools.ephec.be/) a été mise en place. J'ai accès au [GitHub](https://github.com/hdelanno/EPHEC-Tools) du projet afin d'analyser ce qui a été fait les semaines qui suivent.
* Les lignes du temps sont sous forme de fichier Excel pré-formatés qui doivent être remplis par les professeurs puis, une fois traitées, réintroduites sur StiNet.
* Ces départements ont tendance à séparer les quadrimestres en deux **quintes**. Le quadrimestre est ainsi séparé : 
  * Une semaine d'accueil
  * 5 semaines de cours (la première quinte)
  * les congés de mi-quadrimestre
  * une semaine d'évaluation
  * 5 semaines de cours (la seconde quinte)

### Impact des lignes du temps
* Une partie des professeurs ne remplissent pas les lignes du temps.
* Une grosse difficulté est de faire comprendre le concept des lignes du temps aux professeurs.
* La situation est mieux maintenant qu'avant les lignes du temps mais le manque d'interactions avec StiNet impose de l'intégration manuelle des attributions.

### Améliorations de la maquette
* D'autres répartitions devraient pourvoir être proposées : 
  * Un système de template d'alternance qui pourrait être modifié : 
    * Un nombre de périodes une semaine sur deux
    * Un nombre de périodes sur une seule moitié du quadrimestre.
* Il faut être plus précis au niveau des nombres de périodes par semaine. Il faut ainsi savoir les répartir en **sessions horaires**. (Par exemple : 2x2 périodes, 4x1 période ou 1x4 périodes.
* La première année de mise en place des lignes du temps devra être depuis zéro, et ce même pour les départements d’Électromécanique et d'Automatisation qui ont déjà connus un prototype de ce système. A partir de la deuxième, il va falloir réfléchir un moyen de réutiliser les lignes du temps des années académiques précédentes.
* Histoire de ne pas surcharger les professeurs, la documentation de l'utilisation des lignes du temps devra se poser sous forme de foire aux question externe plutôt que des explications, peut être lourdes, à chaque champs du questionnaire d'ajout et de modification des sous-activités.
* Au sein du système de répartition potentielle, il pourrait être intéressant de préciser semaines doivent être consécutives ou non. Si oui, les groupes de semaines doivent pouvoir être plus précisément répartis. Cette dernière solution n'est pas prioritaire. (Par exemple, un groupe de 2 semaines consécutives et un de 3 semaines.)
* En cas de différentes solutions possibles. Le professeur pourrait proposer différents scénarios d'une même ligne du temps. Cette fonctionnalité n'est pas prioritaire.
* Un professeur, lorsqu'il pense une ligne du temps prête, la confirme. Il doit ainsi atteindre une validation de son directeur de département avant de pouvoir être envoyé à la prochaine étape.
* Après d'autres réflexions, il pourrait être intéressant que l'horairiste passe par une interface intermédiaire afin de pouvoir proposer les attributions et les envoyer ensuite vers StiNet. Exercer ce travail sur Hyperplanning pourrait être plus complexe à l'apprentissage qu'un outil dédié intégré à l’infrastructure actuelle de l'EPHEC.
* Pour plus de clarté à l'interface, les congés de mi-quadrimestre doivent être affichés dans les interfaces reprenant chaque semaine d'un quadrimestre.
* Le format de nommage de semaine du style "S1" ne parle qu'aux horairistes et aux étudiants, pas au professeur. Il faut trouver une autre solution comme passer directement par les dates. Ce point sera à clarifier.
* La première semaine de chaque quadrimestre est un cas spécial. Là où la dernière semaine se finira toujours un vendredi, la première semaine ne commence pas toujours un lundi. Les un ou deux premiers jours sont consacrés à l'accueil ou au OnBoarding (à contacter). Le reste de la semaine, si nécessaire doit alors être pris en compte dans l'horaire avec le nombre précis de jours à répartir.