

### Introduction

Le protocole de contrôle de transmission (TCP) est un pilier de la communication réseau moderne, garantissant une transmission de données fiable et gérant la congestion du réseau. Cette synthèse explore les mécanismes avancés de TCP, en se concentrant sur deux aspects : la fiabilité (TRANSP-1) et le contrôle de la congestion (TRANSP-2).

### I. Mécanismes de Fiabilité dans TCP (TRANSP-1)

#### A. Détection et Correction d'Erreurs
TCP utilise des sommes de contrôle pour détecter les erreurs dans les paquets de données. En cas d'erreur, le paquet est rejeté et attendu en retransmission.

#### B. Numéros de Séquence et Accusés de Réception
Chaque octet de données est numéroté séquentiellement, et les récepteurs envoient des paquets d'accusé de réception (ACK) pour confirmer la réception. Les ACK manquants déclenchent des retransmissions.

#### C. Stratégies de Retransmission
TCP utilise plusieurs stratégies pour la retransmission des données :
1. **Retransmission basée sur un délai d'attente :** Si un ACK n'est pas reçu dans un délai spécifique, les données sont renvoyées.
2. **Accusé de réception Dupliqué :** Cela déclenche une retransmission avant l'expiration du délai, augmentant l'efficacité.

#### D. Contrôle de Flux
TCP utilise un mécanisme basé sur une fenêtre pour contrôler la quantité de données envoyées avant de requérir un accusé de réception, empêchant le débordement du tampon chez le récepteur.

### II. Contrôle de la Congestion dans TCP (TRANSP-2)

#### A. Démarrage Lent et Évitement de la Congestion
1. **Démarrage Lent (Slow Start) :** TCP commence la transmission avec un faible débit, augmentant exponentiellement jusqu'au premier événement de perte ou à l'atteinte du seuil.
2. **Évitement de la Congestion :** Au-delà du seuil, la taille de la fenêtre croît linéairement, évitant une congestion brusque.

#### B. Retransmission Rapide et Récupération Rapide
1. **Retransmission Rapide (Fast Retransmit) :** En détectant un paquet manquant via des ACKs dupliqués, TCP renvoie le paquet sans attendre l'expiration du délai.
2. **Récupération Rapide (Fast Recovery) :** Après une retransmission rapide, TCP entre dans cette phase, réduisant moins dramatiquement la fenêtre de congestion qu'après un délai d'expiration, accélérant ainsi la récupération.

#### C. Signalisation de la Congestion du Réseau
1. **Notification de Congestion Explicite (ECN) :** Les routeurs informent les émetteurs d'une congestion imminente, leur permettant d'ajuster leur taux de transmission.
2. **Perte de Paquets :** TCP interprète la perte de paquets comme un signe de congestion, déclenchant des mécanismes de contrôle de congestion.

### Conclusion

Les mécanismes avancés de TCP pour la fiabilité et le contrôle de la congestion sont essentiels pour garantir une communication réseau efficace et stable. En s'ajustant dynamiquement aux conditions du réseau, TCP fournit une base robuste pour la communication sur Internet.

### Bibliographie

1. Anand Seetharam. (2019, 17 juin). TCP Congestion Control [Vidéo]. YouTube. [Lien](https://www.youtube.com/watch?v=kRS4J-m5n04)
2. Contributeurs aux projets Wikimedia. (2002, 26 juillet). Transmission Control Protocol — Wikipédia. [Lien](https://fr.wikipedia.org/wiki/Transmission_Control_Protocol)
3. Donnelly, J. (n.d.). Congestion du réseau (pourquoi vos transferts de fichiers sont lents) - MASV. [Lien](https://massive.io/fr/transfert-de-fichiers/congestion-reseau-transferts-de-fichiers-lents/#network-congestion)
4. E, B. (n.d.). RFC

 5681 : TCP Congestion Control. IETF Datatracker. [Lien](https://datatracker.ietf.org/doc/html/rfc5681#section-4)
5. Ghassan, D. (n.d.). Exploration et évaluation des techniques traditionnelles de contrôle de congestion TCP. [Lien](https://www.researchgate.net/figure/Fast-retransmit-mechanism-of-Tahoe_fig1_257517254)
6. Jean-Patrick, G. (n.d.). Protocole de transport TCP/IP (Université de Lyon). [PDF](https://perso.univ-lyon1.fr/jean-patrick.gelas/img/tcp.pdf)
7. TenDotOne. (2023, 16 mai). TCP Congestion Control Explained Part - 2 [Wireshark] Algorithme | Démarrage lent | Évitement de la Congestion [Vidéo]. YouTube. [Lien](https://www.youtube.com/watch?v=luF5MWuw1DY)
8. W. Eddy, E. (n.d.). RFC 9293 : Transmission Control Protocol (TCP). RFC Editor. [Lien](https://www.rfc-editor.org/rfc/rfc9293.html#name-tcp-congestion-control)