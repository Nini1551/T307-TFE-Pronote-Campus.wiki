# Contraintes et Exigences

Tout projet amène avec lui ses contraintes, qu’elles soient techniques, organisationnelles ou légales. Il est important de pouvoir identifier ces contraintes avec le client, ici Céline BONOMO, afin de pouvoir, par la suite, analyser efficacement les différentes solutions possibles et élaborer des livrables fonctionnels qui y répondent.

## Contraintes techniques

L’EPHEC connaît évidemment déjà une **architecture informatique préexistante** à ce projet. Il est donc évident qu'il est nécessaire d'en prendre compte et d'y intégrer tout ce qui peut être produit au sein de ce Travail de Fin d'Etudes. Voici les diffèrentes applications utilisées au sein de l'EPHEC pour la gestion des horaires : 
* **EPerso** est l'interface utilisateur qui regroupe les informations personnelles de tous les membres de l'EPHEC, qu'ils soient membres du personnel ou étudiants. En cas d'interface à intégrée pour les professeurs, celle-ci devra certainement se retrouvée ici.
* **StiNet** sur lequel repose le **système administratif**. Il s'agit d'une application **Windows Forms** développée en **C#**. Il s'agit d'un outil propriétaire de l'EPHEC.
* un serveur **Windows Azure** qui gère aussi le **système administratif** et permet un suivi cohérent avec la suite Outlook communément utilisé au sein de l'EPHEC.
* une **base de données intermédiaire** qui permet la **synchronisation** entre **StiNet** et le serveur **Azure**. Il s'agit d'un outil propriétaire de l'EPHEC.
* un serveur **Hyperplanning**, édité par **Index Education** qui est utilisé par les **horairistes** de l'EPHEC pour concevoir et géré les **horaires de l'année académique suivante. L'EPHEC héberge ce serveur en **interne** et l'a séparé en **trois applications** différées : une pour l'**année actuelle**, une pour l'**année précédente**, une de **test**.
* une machine virtuelle qui sert à **garantir une connexion administrateur sécurisé au serveur Hyperplanning**.
* un **web service** qui dupliquent les horaires vers une table **Outlook Calendar**, toujours dans un but de cohérence avec l'utilisation de la suite Outlook au sein de l'EPHEC. 
* un système de **génération de fichier Excel**, au format **.xlsx**, qui fait office de système de **monitoring** aux différentes informations personnelles disponible sur **StiNet**  
  
<img width="1103" height="392" alt="Schéma vulgarisé de l'infrastructure de l'EPHEC" src="https://github.com/user-attachments/assets/0fb14350-ac76-47e8-bfb1-4d5e46daa4e6" />


L'EPHEC peut mettre à disposition des **serveurs**, sous forme de **machines virtuelles**, si nécessaire afin de tester des comportements spécifiques. Il n'y a pas de **budget** spécialement alloué à ce projet. Cependant, un autre budget pourrait être étendue dans l'acquisition de **licences de logicielles tiers** si leur usage et leur prix sont argumentés, justifiés et validés.

Le projet doit répondre à des **contraintes temporelles** principalement liées au **calendrier académique** de l'EPHEC. Les **horairistes** doivent, à l'issue d'une certaine date, recevoir l'entièreté des données nécessaires à la création des **horaires** pour l'**année académique** suivante : le **plan des salles** de chaque implantation de l'EPHEC, la **grille horaire académique** et le **cadre académique** qui reprend l'entièreté des **activités académiques**, les **professeurs** responsables et les **groupes classes**. Toute modification faite **hors-délais** doit être exceptionnelle et notifiée directement aux horairistes afin de pouvoir régler l'erreur au plus vite sans problèmes ultérieurs. Voici les échéances pouvant contraindre le projet pour l'année académiquer 2025-2026 : 
* **18/03** : Le **cadre académique** de l'année académique suivante est validé par le **Conseil de gestion** de l'EPHEC.
* **20/04** : Les **attributions** des différents cours doivent être réalisés pour chaque **département**.
* **27/05** : Les **attributions** sont validées, au plus tard, entre les différents **départements**.

## Contraintes organisationnelles 
  
Des **réunions hebdomadaires** sont organisées avec la **cliente**, Céline BONOMO, afin de pouvoir garantir un avancement du projet. Une réunion est aussi organisée, cette fois **toutes les deux semaines**, avec mon **rapporteur**, Pierre-Yves GOUSENBOURGER, afin de convenir à la bonne mise en place académique du Travail de Fin d'Etudes.

## Contraintes légales et réglementaires

Le projet est soumis au cadre légal du **Règlement Général sur la Protection des Données**, ou **RGPD**. Il s'agit du texte réglementaire européen qui harmonise les règles de traitement des données à caractère personnel dans toute l’Union européenne. Entre autres, l'usage de celles-ci doit être cantonné au minimum nécessaire, doit pouvoir être tracer et doit pouvoir être entièrement supprimer sur demande de l'utilisateur.  
  
Pour ce qui est des utilisateurs, s'agissant de membre du personnel de l'EPHEC, ils sont tous responsables face à une **clause de confidentialité** et de **non-divulgation** des données sensibles. De plus, Mme BONOMO en effectue systématiquement un rappel informel lors de l'entrée en fonction des nouveaux membres. Etant toujours lié à leur contrat de travail, les membres du personnel ont certifié avoir pris connaissance de plusieurs document lié aux bonnes moeurs au sein de l'entreprise et de l'enseignement supérieur : 
* le **Réglement des études et des examens**
* le **projet pédagogique, social et culturel des Ecoles du Pouvoir Organisateur**
* le **Réglement du travail**
* le document du **SEGEC "Mission de l'école chrétienne"**