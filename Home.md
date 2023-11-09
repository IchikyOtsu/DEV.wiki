# Cahier des charges
### Client : Mme Géraldine Durant
La cliente est une développeuse Full Stack qui Travaille pour plusieurs petites entreprises dans le développement et la maintenance. La cliente s’occupe de la maintenance de plusieurs sites sur différents hébergeurs.
## Parties prenantes : 
La cliente Mme Durant, moi, éventuellement les clients des sites développés par Mme Durant. 
## Besoins : 
La cliente cherche à centraliser la surveillance des sites et à gagner du temps dans la gestion de la maintenance entre les différents hébergeurs. 
## Fonctionnalités : 
* **Liste des sites** : Madame Durant a la possibilité de consulter une liste exhaustive des sites de ses clients grâce à un tableau de bord. Chaque site est associé à un indicateur d'état, permettant de déterminer s'il fonctionne correctement ou s'il nécessite une intervention.
Priorité : Haute

* **Indicateurs de performances** : En cas de dysfonctionnement d'un site, Madame Durant dispose d'indicateurs de performances qui fournissent des indices sur les problèmes potentiels. Ces indicateurs permettent d'identifier les éventuels soucis liés au chargement de la page, au code, au serveur ou à la connectivité IP.
Priorité : Moyenne

* **Investigation d'un site** : Madame Durant a la capacité d'effectuer des investigations approfondies sur un site spécifique à l'aide d'une interface en ligne de commande. Cette interface lui offre un aperçu de l'état du site, des ports ouverts sur le serveur, ainsi que du temps de chargement de la page d'accueil. De plus, elle peut configurer des tests spécifiques pour chaque site et définir les données à conserver dans l'historique des performances et de la disponibilité.
Priorité : Haute

* **Système de notifications** : En cas de problème sur l'un de ses sites, Madame Durant reçoit une notification sur son poste de travail principal. En cas d'urgence, elle est directement alertée par SMS, lui assurant une réactivité immédiate.
Priorité : Moyenne

## Exigence non fonctionnelle :
* Une fois le développement du produit achevé, la cliente assurera la gestion des maintenances et des débogages éventuels.

* La possibilité d'activer/désactiver les notifications en soirée et pendant le week-end sera laissée à la discrétion de la cliente, selon ses préférences.

## Profils Utilisateurs :
Normalement seul la cliente devrait avoir accès à cette application, touts les autres partis seront impliquer indirectement du fait des données récupérée, liés aux sites et aux Hébergeurs.


## Contraintes : 
La maintenance demande du temps à la cliente car chaque site est sur un hébergeur différent ce qui ne lui laisse plus de temps pour s’adonner au développement et cela limite fortement sa base de clients potentiels. 

Les sites peuvent êtres de natures différentes et l’application doit pouvoir prendre en charge ses différences.
D’un point de vue légal il faut évidemment que les autres clients concernés par les sites soient d’accord et au courant avec le fait que la maintenance sera en partie surveillée et gérée par une application.

## MVP : 
Lors de la première itération, l'outil comprendra déjà un tableau de bord initial présentant quelques sites et leurs indicateurs d'état. De plus, une première version de l'interface en ligne de commande sera disponible, permettant de vérifier la fonctionnalité des sites.

# Gestion du Projet
## Planning :
La tarification demeure sujette à ajustement, mais se situe autour de 40€ par heure de travail réalisée.

Voici une estimation des heures de travail :

- Analyse des besoins et conception : 100h
- Développement : 50h
- Tests et déploiement : 55h

Total d'heure : 205 heures
Estimation du budget total : 8200 €

## Réunions de Feedback :
Conformément aux acceptations, nous tiendrons des réunions de feedback avec la cliente toutes les deux semaines. Ces réunions serviront à discuter de l'avancement du projet, des résultats obtenus et à recueillir les commentaires de la cliente pour effectuer des ajustements au fur et à mesure. L'équipe travaillant sur le projet tiendra quand à elle des réunions hebdomadaires dans le but une approche Agile.