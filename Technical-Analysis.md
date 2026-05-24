# Analyse technique

## Environnement technologique du client

L'environnement de l'EPHEC est caractérisé par une infrastructure reposant sur l'écosystème Microsoft. Le socle applicatif, composé de StiNet et ePerso, est développé en .NET 4.8. Le choix de maintenir la technologie WinForms pour les interfaces lourdes garantit une expérience utilisateur uniforme pour le personnel administratif et une maintenance simplifiée pour l'équipe de développement. Côté stockage, l'architecture s'appuie sur SQL Server en local pour la gestion transactionnelle, doublé d'une synchronisation sur Microsoft Azure. Cette architecture hybride permet de bénéficier du Cloud pour la disponibilité des données tout en conservant la maîtrise des flux critiques au sein du réseau de l'institution.

## Identification des besoins techniques

Le développement du module de _ligne du temps_ répond à des besoins techniques gérés par la structure de l'EPHEC. Le premier objectif est l'intégration au sein des outils de l'EPHEC. Pour plus de facilités, tout sera directement organisé au sein d'ePerso via la base de données Azure? Ces lignes du temps étant préalable à la réalisation des horaires, elle ne doivent pas être interne à l'ERP administratif. Elle a toutefois besoin de pouvoir récupérer les données d'organisation des secteurs, des départements, des groupes classes et des attributions des cours aux professeurs. 

Un besoin d'intégrité des données émerge également : puisque les données saisies par les professeurs servent de base légale et administrative, elles ne peuvent être injectées directement dans le système de production sans un workflow de validation. Techniquement, cela implique la gestion d'états (brouillon, soumis, validé) au sein de la base de données. Enfin, le besoin de synchronisation finale vers ProNote Campus impose une compatibilité avec les formats d'importation de ces outils, qu'il s'agisse de requêtes SQL.

## Schéma de base de données

[Insérer schéma de base de données]