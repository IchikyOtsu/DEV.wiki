
# File Sorter CLI

File Sorter CLI est un script Python conçu pour organiser automatiquement les fichiers dans un répertoire donné en fonction de leur extension. Ce programme utilise des fonctionnalités avancées de Python telles que les générateurs, les décorateurs, les fonctions lambda, ainsi que `filter`, `map`, et les expressions régulières.

## Sommaire

- [Installation et Configuration](#installation-et-configuration)
- [Utilisation](#utilisation)
- [Fonctionnalités Avancées](#fonctionnalités-avancées)

## Installation et Configuration

### Instructions d'installation

1. Clonez le dépôt GitHub : `git clone https://github.com/IchikyOtsu/sortFile/blob/main/sortfile.py`
2. Installez les dépendances : `pip install prompt_toolkit`

## Utilisation

Pour exécuter le script, ouvrez votre terminal et tapez :

```bash
python file_sorter_cli.py
```

Suivez les instructions à l'écran pour indiquer le répertoire source des fichiers à trier.

## Fonctionnalités Avancées

### Générateurs

Utilisés pour parcourir efficacement les fichiers dans un répertoire sans surcharger la mémoire.

### Décorateurs

`log_decorator` est utilisé pour enregistrer le début et la fin des opérations de tri.

### Fonctions Lambda, Filter et Map

- **Lambda** : Utilisé pour des opérations rapides et concises sur les fichiers.
- **Filter** : Filtre les fichiers selon certains critères (par exemple, exclure les fichiers cachés).
- **Map** : Applique des transformations aux chemins des fichiers.

