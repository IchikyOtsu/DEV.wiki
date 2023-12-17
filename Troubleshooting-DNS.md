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

* Après démarrage de la simulation et des services DHCP et DNS, un test avec client1 a été réalisé.
* Utilisation de la commande ping avec l'IP `8.8.8.8` ([www.google.com](http://www.google.com/)) pour tester la connectivité internet.
* J'ai ensuite observer le fichier `/etc/resolv.conf`, aucun DNS n'as été configurer, pour accéder à un DNS il faut alors que DHCP lui transmette l'ip du serveur DNS.

## Explication du problème : 
Afin d'examiner le souci relatif au DNS, l'outil Wireshark s'avère utile pour contrôler si le serveur DHCP communique adéquatement toutes les informations réseau essentielles, y compris l'adresse IP du serveur DNS, lorsqu'un client requiert une adresse IP. Cette vérification nécessite l'initiation d'une capture réseau via Wireshark, suivie d'une nouvelle sollicitation d'adresse IP auprès du serveur DHCP, processus réalisable par la commande `dhclient -r | dhclient`. Une fois cette opération effectuée, l'analyse des données saisies par Wireshark révèle effectivement une lacune : le serveur DHCP omet de fournir les détails relatifs au DNS.

## Proposition de Solution : 
La solution au problème du serveur DHCP qui ne transmet pas l'adresse IP du serveur DNS consiste en une simple modification du fichier de configuration `etc/dhcp/dhcpd.conf`. En ajoutant la ligne `option domain-name-servers 192.168.0.1`;, cette action spécifie explicitement que l'adresse IP du serveur DNS sur le réseau est `192.168.0.1`.

Après avoir ajouter l'option, DHCP transmet enfin le domain name server : 

![Wireshark resolv](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20183114.png)

La commande links me permet de vérifier si la résolution DNS et la connexion internet fonctionne correctement et le résultat est plutôt probant : 

![Links](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20183348.png)

# Situation 2
## Outils

* Tout ceux utilisé dans la première situation.
* **nslookup** : La commande `nslookup `est utilisée pour trouver l'adresse IP correspondant à une URL donnée, et inversement. Cet outil est particulièrement utile pour confirmer que le DNS peut résoudre une URL en son adresse IP associée. J'ai utilisé `nslookup `sur le client afin de tester si le serveur DNS arrivait à localiser l'adresse IP du site www.formation.lab.

![nslookup](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20184247.png)

Suite au démarrage de la simulation et des services DHCP, DNS et SOA, j'ai testé la connexion Internet de `client1` et la fonctionnalité du serveur DNS en utilisant `ping` avec l'adresse IP de `www.google.com`. Le client avait signalé des problèmes d'accès à un site de l'intranet de l'entreprise et non pas à l'internet. 

Pour confirmer ce souci, j'ai réalisé un ping vers `www.formation.lab`, constatant effectivement un problème de résolution de cette URL. Afin d'approfondir l'analyse, j'ai lancé une capture Wireshark sur le réseau et effectué un nouveau ping pour examiner les réponses du DNS. Cette démarche a révélé que le DNS ne renvoie pas l'adresse IP correcte du serveur de l'intranet, mais une adresse différente. De plus, l'utilisation de `nslookup` sur `www.formation.lab` a confirmé que le serveur DNS ne fournissait pas l'adresse IP attendue du serveur web de l'intranet.

![request](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20184939.png)

On peut l'observer avec la commande nslookup [www.formation.lab](http://www.formation.lab/) qui n'abouti pas.

![nslookup](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-17%20184247.png)


