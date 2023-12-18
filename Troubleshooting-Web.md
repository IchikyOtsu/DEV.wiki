* **Nom** : Delcroix
* **Prénom** : Brice
* **Classe** : 2TL2
* **Date** : 17-12-2023

# Situation 1

## Outils
- Commande `links` : Ouvre un site web via une URL en ligne de commande, vérifiant ainsi la connexion internet et la conversion d'URL en adresse IP par le serveur DNS. Je l'ai utilisée tout du long pour tester le service Web de `www.formation.lab`.

## Symptômes Collectés
- Après avoir démarré les serveurs DNS, DHCP et SOA, j'ai essayé de démarrer le serveur web avec la commande `apache2ctl start`, mais Apache2 ne démarrait pas.
- Un message d'erreur indiquait que le module Multi-Processing Module (MPM) n'était pas chargé. Les MPM sont essentiels pour la gestion des connexions réseau et des requêtes HTTP dans Apache. Ceci suggérait un problème de configuration MPM.

  ![Capture d'écran de l'erreur Apache2](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20121359.png)

- J'ai résolu le problème en créant le dossier `/etc/apache2/mods-enabled`, qui était manquant et empêchait l'activation des modules nécessaires.
- J'ai activé les modules avec les commandes suivantes :
  ```bash
  a2enmod mpm_prefork
  a2enmod authz_core
  ```

- Après avoir lancé Apache avec succès, l'utilisation de la commande `links` ne renvoyait pas la page attendue. En examinant le fichier de configuration Apache, j'ai constaté que le serveur écoutait sur le port 8080 au lieu du port 80 standard pour HTTP.
![erreur 8080](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20173420.png)

## Analyse et Explication du Problème
- Le problème initial était dû à l'absence des dossiers `mods-enabled` et `sites-enabled`, ce qui empêchait l'activation des modules et des sites, et par conséquent, le bon fonctionnement d'Apache.
- Une erreur de configuration a été identifiée concernant le port d'écoute d'Apache, configuré sur le port 8080 au lieu du port 80 standard pour HTTP.

## Proposition de Solution
- Pour résoudre ces problèmes :
  1. Créer les dossiers manquants et activer les modules nécessaires :
     ```bash
     mkdir /etc/apache2/mods-enabled
     mkdir /etc/apache2/sites-enabled
     a2enmod mpm_prefork
     a2enmod authz_core
     ```
  2. Modifier le fichier de configuration `apache2.conf` pour corriger la directive `Listen 8080` en `Listen 80`.

## Résultats Attendus
- Après ces modifications, Apache démarre correctement et utilise les pages web sur le port standard HTTP (80). Les requêtes au serveur retournent les pages web configurées sans erreur.

![Plsu erreur](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20173741.png)

# Situation 1
## Outils

## Symptômes Collectés
Après avoir démarrer tout les services (DNS, DHCP, SOA, WWW) , j’ai voulu expérimenter ce que la cliente disait ne pas fonctionner.

En effet, la commande `links http://www.formation.lab` envoie une erreur et l'ajout de `/index.html` répare cette erreur 404. 
![erreur 404](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20174906.png)

Pour observer et comprendre j'ai utilisé Wireshark et analyser les traces en fonction de l'utilisation de la commande. Pour la requête avec l’URL `http://www.formation.lab/index.html` on peut voir en suivant le
Stream TCP que que le client en rouge a fait une requête GET avec comme route de fichier /index.html
et le protocole HTML1.1, suite à cela on à l’host qui spécifie le nom de domaine du serveur
avec www.formation.lab. Ensuite le serveur en bleu va répondre par une requête 200 qui veut
dire que tout est bon avec le contenu du ficher par la suite.

Cependant la commande `http://www.formation.lab`, le client envoie cette même requête sans spécifier le fichier index.html mais le serveur lui répond que la ressource est introuvable avec l'erreur 404. 

![wireshark found](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20175603.png)
![wireshark no found](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20175650.png)