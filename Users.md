# Identification des intervenants

## Présentation du client

Dans le cadre de ce Travail de Fin d'Études, le client est une ASBL : l'**EPHEC**, ou **École Pratique des Hautes Études Commerciales**. Il s'agit d'une institution d'enseignement supérieur francophone qui comprend une Haute École, une École Supérieure d'Enseignement pour Adultes et une École de Formation Continue. La personne responsable du suivi de ce projet est **Céline BONOMO**, Business analyst à l'EPHEC, qui sera ici considérée comme la **cliente** du projet.

Mme BONOMO joue l'intermédiaire principale avec les utilisateurs finaux. De par sa position dans l'entreprise, Mme BONOMO possède une grande connaissance technique et historique du fonctionnement de l'infrastructure et de la méthodologie de développement de l'institution. Son objectif au sein de ce projet est d'automatiser au mieux certains procédés tout en donnant la maîtrise réelle des outils directement aux utilisateurs afin de libérer du temps à l'équipe de développement. 

## Utilisateurs principaux du projet

Cette partie fait office d'archive des différents types d'utilisateurs au sein de ce Travail de Fin d'Études. Chaque rôle doit ainsi y être défini par ses objectifs et ses contraintes.

### Professeurs

Un **professeur** est un membre de l'équipe pédagogique de l'EPHEC qui a la responsabilité d'au moins une **activité académique**. Il doit avoir accès à l'intranet de l'EPHEC. Ce sont les utilisateurs finaux de l'interface de gestion des **lignes du temps** qu'ils doivent pouvoir générer et modifier.

Il existe une sous catégorie de professeurs qui ne donnent qu'un cours ou deux sur l'année : les **professeurs externes**. Ceci ont comme caractéristiques supplémentaires de ne pas être habitué à l'ergonomie de travail et des processus de l'EPHEC.

### Directeurs de département

Un **directeur de département** est responsable de la gestion d'un **département** de l'EPHEC. Il a des accès dédiés au sein de l'infrastructure administrative de l'EPHEC. De par sa position dans l'institution, il a une bonne connaissance du fonctionnement de celle-ci mais n'en maîtrise pas nécessairement tous les tenants et aboutissants techniques. En tant que supérieur hiérarchique direct, il a un droit de regard concernant les décisions des **professeurs** qui sont responsables d'au moins une activité académique au sein de son département. Les directeurs de département pourraient faire partie, dans certains cas critiques, des utilisateurs finaux de l'interface de gestion des **lignes du temps**.

### Horairistes

Un **horairiste** est un membre de l'équipe administrative de l'EPHEC qui a la responsabilité de la création des grilles horaires de l'ensemble des départements de l'EPHEC pour chaque année académique. Pour ce faire, certains horairistes, ceux du campus Galilée, utilisent un logiciel tiers dédié : **Hyperplanning**. Ils ont les connaissances nécessaires à la gestion des données brutes directement issues de **StiNet**. Ce sont les utilisateurs finaux de l'intégration administrative des **lignes du temps** vers StiNet et Hyperplanning.

### Administrateurs techniques

Les **administrateurs techniques** comprennent toutes les personnes ayant les droits administrateurs au sein de l'infrastructure de l'EPHEC et, plus précisément, l'équipe de développement de l'EPHEC. Leur rôle est de développer, corriger et maintenir les différents outils de l'institution. De par leur position dans l'EPHEC, ils ont une importante connaissance technique de l'ensemble de la gestion informatique de l'infrastructure. Il est important que les administrateurs puissent avoir des logs continus de la situation et des vérifications tierces du bon fonctionnement de l'intégration des modules.

## Utilisateurs indirects du projet

Certains utilisateurs ne sont pas directement impactés par les objectifs de ce Travail de Fin d'Études mais plutôt par les conséquences de ceux-ci. Il peut être pertinent de les inclure dans une réflexion globale mais, dans les faits, ces utilisateurs ne le seront pas directement au sein de ce projet.

### Étudiants

Il pourrait sembler étonnant qu'un projet qui mène à la génération des horaires d'une institution d'enseignement n'inclue pas les **étudiants**. Néanmoins, le sujet relève de la gestion administrative de l'EPHEC et concerne plutôt son personnel. Ainsi, les étudiants ne seront jamais les utilisateurs finaux, ni de l'interface de gestion des lignes du temps, ni de celles-ci au sein d'Hyperplanning.

