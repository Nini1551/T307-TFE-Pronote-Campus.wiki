# Stratégie de validation

## Objectifs de la validation

La stratégie de validation a pour objectif premier de garantir l'intégrité et la fiabilité des données tout au long de la chaîne de traitement, du professeur jusqu'à l'outil de planification Hyperplanning. Il s'agit de s'assurer que le module « ligne du temps » respecte scrupuleusement les règles métier de l'EPHEC, notamment la répartition des heures sur les 30 semaines académiques et la gestion des sous-activités. Au-delà de l'aspect purement technique, la validation vise à confirmer que l'interface WinForms reste ergonomique et performante malgré la dette technique du framework .NET 4.8, évitant ainsi toute régression sur l'ERP StiNet qui reste le cœur administratif de l'institution.

## Approche globale de validation

L'approche retenue suit un cycle de tests progressifs, partant du code isolé pour remonter vers l'expérience utilisateur finale. Cette méthode permet d'identifier les bugs le plus tôt possible, particulièrement les erreurs de calcul dans la répartition des heures qui pourraient fausser les horaires futurs. Elle s'articule autour de quatre niveaux de vérification, allant du test unitaire automatisé jusqu'à la mise en situation réelle sur un environnement miroir.

### Validation individuelle

La validation individuelle, ou tests unitaires, se concentre sur les composants isolés du module. Dans le contexte de la ligne du temps, cela concerne principalement la logique algorithmique : calcul du solde d'heures restantes, vérification de la validité d'une saisie par rapport au total de l'activité d'apprentissage (AA), et formatage des données. En l'absence de gestionnaire de test préalable dans l'infrastructure actuelle, ce projet propose l'introduction d'un framework de test (tel que NUnit ou MSTest) compatible avec .NET 4.8. Cette approche permet d'automatiser la vérification des cas limites, comme la saisie d'heures négatives ou le dépassement du quota annuel, garantissant une base de code saine avant l'intégration.

### Validation fonctionnelle

Cette étape vérifie que les fonctionnalités répondent aux exigences métier décrites dans le cahier des charges. L'accent est mis sur le workflow de validation administrative : on teste si une ligne du temps soumise par un professeur arrive bien dans l'interface des Directeurs de département, et si ces derniers peuvent effectivement la valider ou la renvoyer pour correction. On valide également que les contraintes de "sous-activités" (besoins en locaux spécifiques) sont correctement enregistrées dans la base intermédiaire et qu'aucune donnée n'est altérée lors du processus d'approbation.

### Validation d’intégration dans l’environnement client

Il s'agit ici de l'étape la plus technique, car elle teste la communication entre les différents silos de l'infrastructure EPHEC. On valide la synchronisation entre la base locale SQL Server de StiNet, la base tampon de validation et la base Azure. Un point d'attention particulier est accordé à l'import vers Hyperplanning/ProNote Campus. On vérifie que les services web unitaires ou les jobs SQL traduisent sans erreur les lignes du temps en événements d'horaire bruts. Cette phase s'appuie sur l'analyse rigoureuse des logs générés par les services web pour détecter tout rejet de donnée ou conflit de synchronisation asynchrone.

### Validation utilisateur et recette client

La recette finale implique les utilisateurs finaux : un échantillon de professeurs, les directeurs de département et les horairistes. L'objectif est de s'assurer que l'outil est intuitivement utilisable au sein de l'environnement WinForms connu. Pour les horairistes, la validation porte sur la qualité des données reçues : l'information est-elle assez claire pour construire l'horaire sans devoir contacter le professeur ? Cette étape confirme que la solution apporte le gain d'efficience attendu et remplace avantageusement les anciennes méthodes disparates basées sur Excel ou Outlook.

## Outils de validation utilisés

Pour mener à bien cette stratégie, plusieurs outils sont mobilisés. Le débogueur de Visual Studio reste l'outil central pour le développement, complété par le nouveau framework de test intégré pour la validation automatisée. SQL Server Management Studio (SSMS) est utilisé de manière intensive pour exécuter des requêtes de vérification sur la base tampon et Azure, garantissant la cohérence des données après chaque action utilisateur. Enfin, la présence d'un serveur de test dédié permet d'isoler ces vérifications de l'environnement de production, offrant un bac à sable sécurisé pour simuler des imports massifs de données sans risque pour l'institution.

## Critères de validation et de réussite

Le succès du projet est conditionné par des indicateurs clairs et mesurables. Premièrement, l'intégrité des données doit être totale : 100% des lignes du temps validées par les directeurs doivent être présentes et conformes dans Hyperplanning. Deuxièmement, la stabilité du système est impérative ; aucune régression ne doit être observée dans les fonctions existantes de StiNet. Enfin, le critère d'efficience opérationnelle sera validé par les horairistes : la réduction du temps de traitement manuel et la disparition des ambiguïtés dans les demandes des professeurs constitueront la preuve finale de la réussite du module.

## Validation intégrée et finale

La validation intégrée consiste en un test "bout-en-bout" (end-to-end) sur le serveur de test de l'EPHEC. On y simule un cycle académique complet : création de lignes du temps complexes par plusieurs professeurs, validation centralisée par les directeurs, synchronisation Azure, et import final dans une instance de test d'Hyperplanning. Ce test à grande échelle permet de valider la montée en charge du système et la robustesse des jobs de synchronisation avant le déploiement général sur les quatre implantations.

## Documentation et traçabilité des tests

Chaque phase de test fait l'objet d'une documentation rigoureuse. Un plan de tests répertorie les scénarios prévus, les résultats attendus et les résultats obtenus. Les anomalies rencontrées, identifiées via les logs ou les tests unitaires, sont consignées dans un rapport de bugs précisant leur criticité. Cette traçabilité est essentielle pour le TFE, car elle prouve la rigueur de la démarche d'ingénierie et constitue une base de connaissances précieuse pour la maintenance future du module par l'équipe de développement.