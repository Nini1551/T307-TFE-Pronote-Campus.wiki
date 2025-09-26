# Identification des intervenants

## Présentation du client

La cliente de ce projet est **Céline BONOMO**, Business analyst pour l'EPHEC. Dans le cadre de ce **Travail de Fin d'Etudes**, elle représente l'EPHEC et joue l'intermédiaire principale avec les utilisateurs finaux. De par sa position dans l'entreprise, Céline y a évidemment une grande connaissance technique et historique du fonctionnement de l'infrastructure et de la méthodologie de développement de l'institution.  
  
L'objectif de Céline au sein de ce projet est d'automatiser au mieux certains procédés tout en responsabilisant les utilisateurs afin de libérer du temps à l'équipe de développement. Dans la situation actuelle, celle-ci a tendance à devoir intégrer et corriger elle-même certaines données au sein de StiNet, ce qui représente une perte de temps considérable sur le long terme.

## Utilisateurs principaux du projet

Cette partie fait office d'archive des différents types d'utilisateur au sein de ce Travail de Fin d'Etudes. Chaque rôle doit ainsi y être défini par ses objectifs et ses contraintes.

### Professeurs

Un **professeur** est un membre de l'équipe pédagogique de l'EPHEC qui a la responsabilité d'au moins une **activité académique**. Il doit avoir des accès à l'intranet de l'EPHEC. Ce sont les utilisateur finaux de l'interface de gestion des **lignes du temps** qu'ils doivent pouvoir générer et modifier.

### Directeurs de département

Un **directeur de département** est responsable de la gestion d'un **département** de l'EPHEC. Il a des accès dédiés au sein de l'infrastructure administrative de l'EPHEC. Dr par sa position dans l'institution, il a une bonne connaissance du fonctionnement de celle-ci mais n'en maîtrise pas necessairement tous les tenants et aboutissants techniques. En tant que supérieur hiérarchique direct, il a un droit de regard concernant les décisions des **professeurs** qui sont responsables d'au moins une activité académique au sein de son département. Les directeurs de département pourraient faire partie, dans certains cas critiques, des utilisateurs finaux de l'interface de gestion des **lignes du temps**.

### Horairistes

Un **horairiste** est un membre de l'équipe administrative de l'EPHEC qui a la responsabilité de la création des grilles horaires de l'ensemble des départements de l'EPHEC pour chaque année académique. Pour ce faire, les horairistes utilisent un logiciel tiers dédié : **Hyperplanning**. Ils ont les connaissances nécessaire à la gestion des données brutes directement issues de **StiNet**. Ce sont les utilisateurs finaux de l'intégration administrative des **lignes du temps** vers StiNet et Hyperplanning.

### Administrateurs techniques

Les **administrateurs techniques** comprennent toutes personnes ayant les droits administrateurs au sein de l'infrastructure de l'EPHEC et, plus précisément, la gestion des horaires. Leur rôle est de développer, corriger et maintenir les différents outils de l'institution. De par leur position dans l'EPHEC, ils ont une importante connaissance technique de l'ensemble de la gestion informatique de l'infrastructure. Il est important que les administrateurs puissent avoir une vue sur la gestion des **lignes du temps** au sein de l'infrastructure administrative en cas de problèmes.