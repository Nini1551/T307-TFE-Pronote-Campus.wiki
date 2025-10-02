# Identification des intervenants

## Présentation du client

Dans le cadre de ce Travail de Fin d'Etudes, le client est une entreprise ASBL : l'**EPHEC**, ou **École Pratique des Hautes Études Commerciales**. Il s'agit d'une institution d'enseignement supérieur francophone qui comprend une Haute École, une École Supérieure d'Enseignement pour Adultes et une École de Formation Continue. la personne responsable pour le suivi de ce projet est **Céline BONOMO**, Business analyst pour l'EPHEC, qui sera ici considéré comme la **cliente** du projet. 

Mme BONOMO joue l'intermédiaire principale avec les utilisateurs finaux. De par sa position dans l'entreprise, Mme BONOMO possède une grande connaissance technique et historique du fonctionnement de l'infrastructure et de la méthodologie de développement de l'institution. Son objectif au sein de ce projet est d'automatiser au mieux certains procédés tout en responsabilisant les utilisateurs afin de libérer du temps à l'équipe de développement. Dans la situation actuelle, celle-ci a tendance à devoir intégrer et corriger elle-même certaines données au sein de StiNet, ce qui représente une perte de temps considérable sur le long terme.

## Utilisateurs principaux du projet

Cette partie fait office d'archive des différents types d'utilisateurs au sein de ce Travail de Fin d'Études. Chaque rôle doit ainsi y être défini par ses objectifs et ses contraintes.

### Professeurs

Un **professeur** est un membre de l'équipe pédagogique de l'EPHEC qui a la responsabilité d'au moins une **activité académique**. Il doit avoir accès à l'intranet de l'EPHEC. Ce sont les utilisateurs finaux de l'interface de gestion des **lignes du temps** qu'ils doivent pouvoir générer et modifier.

### Directeurs de département

Un **directeur de département** est responsable de la gestion d'un **département** de l'EPHEC. Il a des accès dédiés au sein de l'infrastructure administrative de l'EPHEC. De par sa position dans l'institution, il a une bonne connaissance du fonctionnement de celle-ci mais n'en maîtrise pas nécessairement tous les tenants et aboutissants techniques. En tant que supérieur hiérarchique direct, il a un droit de regard concernant les décisions des **professeurs** qui sont responsables d'au moins une activité académique au sein de son département. Les directeurs de département pourraient faire partie, dans certains cas critiques, des utilisateurs finaux de l'interface de gestion des **lignes du temps**.

### Horairistes

Un **horairiste** est un membre de l'équipe administrative de l'EPHEC qui a la responsabilité de la création des grilles horaires de l'ensemble des départements de l'EPHEC pour chaque année académique. Pour ce faire, les horairistes utilisent un logiciel tiers dédié : **Hyperplanning**. Ils ont les connaissances nécessaires à la gestion des données brutes directement issues de **StiNet**. Ce sont les utilisateurs finaux de l'intégration administrative des **lignes du temps** vers StiNet et Hyperplanning.

### Administrateurs techniques

Les **administrateurs techniques** comprennent toutes les personnes ayant les droits administrateurs au sein de l'infrastructure de l'EPHEC et, plus précisément, la gestion des horaires. Leur rôle est de développer, corriger et maintenir les différents outils de l'institution. De par leur position dans l'EPHEC, ils ont une importante connaissance technique de l'ensemble de la gestion informatique de l'infrastructure. Il est important que les administrateurs puissent avoir une vue sur la gestion des **lignes du temps** au sein de l'infrastructure administrative en cas de problème.

## Utilisateurs indirects du projet

Certains utilisateurs ne sont pas directement impactés par les objectifs de ce Travail de Fin d'Etudes mais plutôt par les conséquences de ceux-ci. Il peut-être pertinent de les inclure dans une réflexion globale mais, dans les faits, ces utilisateurs ne le seront pas directement au sein de ce projet.

### Etudiants

Il pourrait être étonnant qu'un projet qui amène à la génération des horaires d'une institution d'enseignement n'inclut pas les **étudiants**. Néanmoins, le sujet est inclus dans la gestion administrative de l'EPHEC et concerne plutôt son personnel. Ainsi, les étudiants ne seront jamais les utilisateurs finaux, ni de l'interface de gestion des lignes du temps, ni de celles-ci au sein d'Hyperplanning. 
