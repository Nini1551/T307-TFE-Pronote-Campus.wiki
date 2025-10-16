# 14/10/25 : EPHEC - Louvain-la-Neuve
## Présence
* BONOMO Céline - Cliente du TFE ; Business Analyst de l'EPHEC
* HUYBRECHTS Louis - Auteur du TFE

## Questions préparatoires
**/**

## Compte-Rendu
### Maquette
* Certaines activités académiques sont réparties sur les **deux quadrimestre** de l'année académique. Pour celles-ci, une même sous-activité doit pouvoir être répartie sur un seul ou les deux quadrimestre. Dans le second cas, chaque répartition des périodes par semaine doit être dédoublée.
* Les lignes du temps n'ont pas pour finalité de gérer les **interrogations de mi ou de fin de quadrimestre**. L'EPHEC souhaite que ce genre de chose soit géré à part.
* Afin d'être plus visibles, il est important de maximiser la taille des fenêtres de l'interface.
* En tant que professeur, je souhaite pouvoir consulter un compteur du nombre de périodes qui m'est encore attribué pour l'activité académique afin que je n'assigne pas trop ou trop peu d'heures à mes différentes sous-activités.
* Adapter message commentaire
* Le professeur doivent avoir plusieurs moyen de proposer une répartition du nombres de périodes de cours sur les semaines de l'année académique. Pour le moment, trois types de répartitions sont proposés, de la plus libre à la plus restrictive
  * La méthode **périodique** : Le professeur propose un nombre de **périodes de cours** par semaine et un nombre de semaines ou la sous-activité est donné pendant l'année académique, par défaut chaque semaine. L'horairiste est ainsi libre de poser le nombre de périodes sur les semaines qui sont le plus arrangeante.
  * La méthode **potentielle** : Le professeur propose toujours un nombre de période de cours par semaine ainsi qu'un nombre de semaines pour l'année académique, mais il peut donner ses semaines de préférences. Le professeur doit évidemment donner un nom égal ou supérieur au nombre de semaines qu'il a indiqué. L'horairiste reçoit ainsi certaines limites avec des semaines qui ne conviennent pas à la sous activité.
  * La méthode **précise** : Le professeur répartie pour chaque semaine le nombre de périodes dont il a besoin pour la sous-activité. Il s'agit de la solution la plus restrictive pour l'horairiste.
* En cas de sous-activité sur les deux quadrimestres, le professeur peut sélectionner deux répartitions différentes si besoin.
* Afin de limiter les erreurs et les doublons, le nom des sous-activités est sélectionnable parmi une liste établie selon les besoins globaux de la haute école (*cours théorique*, *travaux pratiques*, ...) ou des besoins plus précis pour chaque secteur ou département (*laboratoire*, *visite externe*, ...).

* Type local
* Nom = Nom + Q
* nbr période/semaine = 2
* colonne nbr d'heure pour un groupe
* classe = groupe
* compteur pour chaque sous-activité

