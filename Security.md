# Stratégie de sécurité et RGPD

## Identification des biens à protéger

Dans le cadre de ce projet, les biens à protéger se divisent en deux catégories majeures. D'une part, les données à caractère personnel (DCP) : bien que le système ne manipule pas de données étudiantes, il traite l'identité des professeurs, leurs charges de travail et leurs répartitions horaires. D'autre part, le patrimoine informationnel de l'EPHEC : l'association des cours (AA), les structures de bacheliers et les besoins logistiques constituent des données stratégiques dont l'altération ou la perte compromettrait la rentrée académique. L'intégrité de la "ligne du temps" est donc le bien le plus critique à préserver.

## Analyse des menaces et priorisation des risques

La menace principale réside dans l'usurpation d'identité ou l'accès non autorisé, qui permettrait à un utilisateur de modifier la planification d'un collègue, créant ainsi des conflits insolubles dans Hyperplanning. Un autre risque majeur est la rupture d'intégrité lors de la synchronisation : une injection de données malformées entre la base tampon et StiNet pourrait corrompre l'ERP administratif. Enfin, le risque de divulgation de données professionnelles est pris en compte, car la visibilité des lignes du temps doit être strictement cloisonnée par département pour respecter la confidentialité des charges de travail.

## Stratégie de protection et contre-mesures

### Sécurité des accès et authentification

La sécurité des accès repose sur l'Active Directory (AD) de l'EPHEC, agissant comme fournisseur d'identité unique. Bien que l'infrastructure AD soit gérée de manière externe au projet, le module WinForms s'y interface pour authentifier les utilisateurs. L'analyse théorique de cette intégration repose sur le protocole de challenge-réponse de Windows, garantissant que seule une session active et autorisée sur le réseau de l'école peut interagir avec StiNet. Un contrôle d'accès basé sur les rôles (RBAC) est ensuite appliqué au sein de l'application pour limiter les droits des professeurs à leurs propres cours et ceux des directeurs à leur périmètre de validation.

### Sécurité des données

La protection des données est assurée par une architecture de sas de sécurité. La base de données tampon (staging) sert de barrière physique et logique : aucune donnée saisie par un professeur n'est injectée directement dans le cœur de l'ERP StiNet sans une validation préalable. Au niveau du stockage, les bases SQL Server locales et les instances Azure bénéficient de politiques de sauvegarde rigoureuses, garantissant la résilience face aux pannes matérielles. La cohérence des données est maintenue par des contraintes d'intégrité référentielle strictes, empêchant toute association de cours orpheline.

### Sécurité des communications

L'ensemble des échanges de données entre le client WinForms et les serveurs, ainsi que les flux vers Azure, s'effectuent via des canaux chiffrés. L'utilisation du protocole TLS pour les appels de services web vers Hyperplanning/ProNote garantit la confidentialité des échanges "en vol". Le flux de synchronisation entre l'environnement on-premise et le cloud est isolé, protégeant ainsi l'infrastructure administrative de l'EPHEC contre les interceptions malveillantes sur le réseau public.

### Sécurité des environnements et hébergement

Le projet suit une stricte segmentation des environnements. Le serveur de test, mentionné précédemment, permet de valider les montées en charge et les scripts de synchronisation sans mettre en péril les données de production. L'hébergement on-premise de StiNet offre un contrôle total sur l'accès physique aux serveurs de données, tandis que l'extension Azure est configurée pour n'accepter que les connexions provenant des adresses IP certifiées de l'institution, limitant ainsi la surface d'attaque.

## Conformité RGPD

Le projet s'inscrit dans une démarche de Privacy by Design. Bien que les données étudiantes soient exclues du périmètre, le traitement des données des professeurs est soumis au RGPD. La centralisation des "lignes du temps" au sein de StiNet permet de supprimer l'usage de fichiers Excel locaux, réduisant ainsi drastiquement le risque de fuite accidentelle. Le principe de minimisation est appliqué : seules les informations strictement nécessaires à la confection de l'horaire sont collectées.

## Justification des contre-mesures

Les solutions retenues équilibrent sécurité et contraintes techniques. L'utilisation de l'AD existant évite la création d'un silo de mots de passe supplémentaire, réduisant les vecteurs d'attaque. Le passage par une base tampon de validation est justifié par la nécessité de gouvernance des données : il transforme une contrainte technique en un point de contrôle administratif indispensable. Enfin, l'usage de serveurs de test miroirs est la seule contre-mesure efficace contre le risque de corruption de la base administrative lors d'imports massifs.

## Plan de suivi et d’audit

La traçabilité des actions est assurée par un journal d'audit (Logs) intégré au module. Chaque soumission, modification ou validation d'une ligne du temps est tracée avec l'horodatage et l'identifiant utilisateur issu de l'AD. Ces logs, combinés aux rapports d'erreurs des services web d'Hyperplanning, permettent une surveillance continue de la santé du système. En cas d'anomalie, cette traçabilité permet de remonter à la source de l'erreur, garantissant ainsi une réactivité optimale de l'équipe de développement.