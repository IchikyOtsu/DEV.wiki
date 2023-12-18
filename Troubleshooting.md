* **Nom** : Delcroix
* **Prénom** : Brice
* **Classe**: 2TL2
* **Date** : 17-12-23

# Situation 1

## Outils
### 1. Ifconfig
- **Description**: Permet de consulter les caractéristiques réseau d'un appareil, telles que l'adresse IP et l'état de la connexion.
- **Utilisation Personnelle**: Vérification de l'attribution d'une IP valide à `client1` par le serveur DHCP.

![Image représentant l'utilisation de la commande Ifconfig](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20173510.png)

### 2. Ping
- **Description**: Analyse la connectivité réseau d'un client, utilisable avec une adresse IP ou une URL pour tester leur réponse.
- **Utilisation Personnelle**: Test de la connectivité internet de `client1`. Test réussi avec une adresse IP, mais échec avec une URL. le problème réside probablement dans la résolution DNS.

![Image représentant l'utilisation de la commande Ping](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20173738.png)

### 3. Dig
- **Description**: Vérifie le bon fonctionnement d'un serveur DNS avec une URL spécifique.
- **Utilisation Personnelle**: Utilisation de `dig` sur `client1` avec l'IP du DNS pour confirmer la connectivité internet et le bon fonctionnement du serveur DNS (indiqué par "NOERROR").

![Image représentant l'utilisation de la commande Dig](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20174129.png)

### 4. Links
- **Description**: Ouvre un site web via une URL en ligne de commande, vérifiant ainsi la connexion internet et la conversion d'URL en adresse IP par le serveur DNS.
- **Utilisation Personnelle**: Employé après la résolution du bug pour confirmer la connectivité internet de `client1`.

**Voir proposition de solution.**

### 5. Wireshark
- **Description**: Application d'analyse des paquets réseau, permettant de lire leur contenu et de détecter des erreurs dans les protocoles applicatifs.
- **Utilisation Personnelle**: Analyse des informations transmises entre le serveur DHCP et `client1`, révélant l'absence de l'adresse IP du serveur DNS.

![Image représentant l'utilisation de Wireshark](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20180927.png)


## Symptômes Collectés
* Apache2 ne démarre pas, ce qui laisse à penser que le service web n'est pas opérationnel. 

![apache2](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20121359.png)

* Il est noté que la config Multi-Processing Module n'est pas chargé. Les MPM sont responsables de la gestion des connexions réseau et des requêtes HTTP dans Apache. Le problème vient donc probablement de la configuration MPM.

* 
## Explication du problème : 


## Proposition de Solution : 

