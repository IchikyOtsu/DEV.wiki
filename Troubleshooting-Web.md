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


# Situation 2

## Outils Utilisés
- Commande Links comme [dans la situation 1.](https://github.com/IchikyOtsu/DEV/wiki/Troubleshooting-Web#outils)
- Wireshark : Application d'analyse des paquets réseau, permettant de lire leur contenu et de détecter des erreurs dans les protocoles applicatifs. Je l'ai utilisé pour analyser les requêtes HTTP afin de voir la différence entre les deux commandes (avec et sans /index.html)

## Symptômes Collectés
- Après le démarrage des services DNS, DHCP, SOA et WWW, une anomalie a été observée lors de l'utilisation de la commande `links http://www.formation.lab`.
- L'URL mentionnée renvoyait une erreur 404, tandis que l'ajout de `/index.html` à l'URL (`http://www.formation.lab/index.html`) résolvait cette erreur.

  ![Erreur 404](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20174906.png)

- L'utilisation de Wireshark a révélé que lors de l'accès à `http://www.formation.lab/index.html`, le client effectuait une requête GET réussie, tandis que l'accès à `http://www.formation.lab` sans spécifier `index.html` entraînait une réponse 404 du serveur.

  ![Wireshark - Succès](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20175603.png)

  ![Wireshark - Échec](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20175650.png)

## Analyse et Explication du Problème
- Le problème identifié réside dans la configuration d'Apache. Lorsqu'une URL spécifique n'est pas fournie, Apache doit être configuré pour servir un fichier par défaut, généralement `index.html`. La configuration actuelle ne spécifiait pas ce comportement, entraînant des erreurs 404 pour les requêtes sans chemin de fichier spécifique.
- De plus, après avoir corrigé le problème initial, le contenu HTML était servi comme texte brut, indiquant un problème avec la gestion des types MIME par Apache.

## Proposition de Solution
1. **Configuration de `DirectoryIndex` dans Apache** :
   - Ajout de la directive `DirectoryIndex index.html` dans `apache2.conf`. Cette directive indique à Apache de servir automatiquement `index.html` lorsqu'aucun fichier spécifique n'est demandé dans l'URL.
   - Ajout dans `apache2.conf` :
     ```
     DirectoryIndex index.html
     ```
2. **Activation du Module `dir`** :
   - Exécution de `a2enmod dir` pour activer le module gérant `DirectoryIndex`. Ce module est essentiel pour que la directive `DirectoryIndex` fonctionne correctement.

3. **Résolution du Problème de Type MIME** :
   - Activation du module `mime` avec `a2enmod mime`. J'ai eu la surprise de voir ma page en HTML brut, ce module est nécessaire pour que Apache puisse correctement identifier et servir les fichiers HTML avec le type MIME `text/html`.

4. **Redémarrage d'Apache** :
   - Redémarrage du serveur Apache avec `apache2ctl start` pour appliquer les modifications.

5. **Vérification** :
   - Test de l'accès à `http://www.formation.lab` via la commande `links` pour confirmer que la page s'affiche correctement et que le problème est résolu.

![reussi](https://github.com/IchikyOtsu/DEV/blob/main/Capture%20d'écran%202023-12-18%20182432.png)
