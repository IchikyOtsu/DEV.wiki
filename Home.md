# Cahier des charges
### Client : Mme Géraldine Durant
La cliente est une développeuse Full Stack qui Travaille pour plusieurs petites entreprises dans le développement et la maintenance. La cliente s’occupe de la maintenance de plusieurs sites sur différents hébergeurs.
## Parties prenantes : 
La cliente Mme Durant, moi, éventuellement les clients des sites développés par Mme Durant. 
## Besoins : 
La cliente cherche à centraliser la surveillance des sites et à gagner du temps dans la gestion de la maintenance entre les différents hébergeurs. 
## Fonctionnalités : 
Dashboard dans le langage de programmation Python : 

*	 Il faut une liste qui répertorie tous les sites. 
* 	Chaque site aurait des indicateurs pour différents états de fonctionnement permettant à la cliente de voir l’état d’un service dans la liste des sites. 
* 	Une autre interface permettant de pouvoir investiguer plus en profondeur un site en particulier en ligne de commande.
* 	Il faut pouvoir personnaliser les tests pour chaque site et en enregistrer la configuration.
* 	Il faut pouvoir garder en mémoire les différentes données que la cliente voudra sauvegarder.
* 	Il faut un système de notification sur le poste de travail en cas de problème et trouver un moyen pour l’application de joindre la cliente en cas d’urgence durant le weekend et la nuit.
## Exigence non fonctionnelle :
•	L’application doit être sécurisée pour empêcher quelqu’un d’autre que la cliente d’accéder à des données sensibles.
•	L’application doit pouvoir fonctionner peu importe son environnement.
•	L’application doit être performante pour donner les informations rapidement et de manière fiable. 

## Profils Utilisateurs :
Normalement seul la cliente devrait avoir accès à cette application, touts les autres partis seront impliquer indirectement du fait des données récupérée, liés aux sites et aux Hébergeurs.


## Contraintes : 
La maintenance demande du temps à la cliente car chaque site est sur un hébergeur différent ce qui ne lui laisse plus de temps pour s’adonner au développement et cela limite fortement sa base de clients potentiels. 

Les sites peuvent êtres de natures différentes et l’application doit pouvoir prendre en charge ses différences.
D’un point de vue légal il faut évidemment que les autres clients concernés par les sites soient d’accord et au courant avec le fait que la maintenance sera en partie surveillée et gérée par une application.

## MVP : 
L’application devra disposer de plusieurs fonctionnalités viables avant l’éventuel mise en service : 
	* L’interface graphique n’est pas une priorité car la cliente est familière avec cet environnement, pour commencer le MVP serait en ligne de commande. Il pourra être développé par la suite si le produit correspond aux besoins.
* 	Liste et synchronisation de tous les sites au même endroit avec les informations sur leurs états.
* Le système de notification est important et nécessite d’être en place dès le déploiement au moins sur le poste de travail. 
* 	Pouvoir effectuer des tests manuellement sur chaque site en invite de commande.

## Gestion du Projet
### Planning :

Phase de Préparation (Semaines 1-2) 50 heures/homme
Réunion de lancement du projet avec la cliente pour clarifier les objectifs et les attentes.
Analyse détaillée des besoins et des fonctionnalités du projet.
Planification des ressources, y compris l'affectation de l'équipe de développement.
Phase de Conception (Semaines 3-6) 150 heures/homme
	* Conception détaillée de l'architecture de l'application.
* 	Spécification technique des composants clés.
* 	Validation de la conception avec la cliente.
Phase de Développement (Semaines 7-12) 450 heures/homme
	* Implémentation des fonctionnalités de base, y compris la liste des sites, les tests personnalisables et la gestion des données.
* 	Mise en place du système de notification.
* 	Intégration des fonctionnalités du MVP.
Phase de Tests et de Révision (Semaines 13-16) 150 heures/homme
	* Tests approfondis de toutes les fonctionnalités.
* 	Corrections des bogues et des problèmes de performance.
* 	Révision finale avec la cliente.
Phase de Déploiement (Semaines 17-18) 70 heures/homme
	* Préparation de l'environnement de production.
* 	Déploiement de l'application en ligne de commande pour le MVP.
* Phase de Suivi et de Réunions (Semaines 19 et suivantes) 50 heures/homme
	* Lancement du MVP.
* 	Réunions de feedback bihebdomadaires avec la cliente pour discuter des résultats et des ajustements nécessaires.
* 	Développement itératif pour ajouter des fonctionnalités graphiques et d'autres améliorations, en fonction des retours de la cliente.
## Réunions de Feedback :
Conformément aux acceptations, nous tiendrons des réunions de feedback avec la cliente toutes les deux semaines. Ces réunions serviront à discuter de l'avancement du projet, des résultats obtenus et à recueillir les commentaires de la cliente pour effectuer des ajustements au fur et à mesure.

Total 920Heures/homme  avec un tarif de 50 euro par heure.
