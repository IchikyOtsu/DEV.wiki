
# File Sorter CLI

File Sorter CLI est un script Python conçu pour organiser automatiquement les fichiers dans un répertoire donné en fonction de leur extension. Ce programme utilise des fonctionnalités avancées de Python telles que les générateurs, les décorateurs, les fonctions lambda, ainsi que `filter`, `map`, et les expressions régulières.

## Sommaire

- [Installation et Configuration](#installation-et-configuration)
- [Utilisation](#utilisation)
- [Fonctionnalités Avancées](#fonctionnalités-avancées)

## Liens Utiles : 
[Liens de la vidéo de démonstration ](https://ephec-my.sharepoint.com/:v:/g/personal/he202194_students_ephec_be/ESsVuHcoANdIhHzcIcbdVDMB25J0Qsai9f9_0YZQgHSNrA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=sfUSKe)

[Liens vers le repo GitHub](https://github.com/IchikyOtsu/sortFile)

[Liens vers le fichier principal du code ](https://github.com/IchikyOtsu/sortFile/blob/main/sortfile.py)
## Installation et Configuration

### Instructions d'installation

1. Clonez le dépôt GitHub : `git clone https://github.com/IchikyOtsu/sortFile`
2. Installez les dépendances : `pip install prompt_toolkit`

## Utilisation

Pour exécuter le script, ouvrez votre terminal et tapez :

```bash
python file_sorter_cli.py
```

Suivez les instructions à l'écran pour indiquer le répertoire source des fichiers à trier.

## Fonctionnalités Avancées

### 1. Générateurs

- **Intérêt** : Les générateurs sont utiles pour gérer des séquences de données sans les charger entièrement en mémoire. Cela les rend particulièrement adaptés pour travailler avec de grands répertoires de fichiers.
- **Fonctionnement** : Un générateur est une fonction qui utilise `yield` pour retourner des données une par une, plutôt que de retourner toutes les données à la fois.
- **Démonstration dans le programme** : 
  - `file_generator` parcourt chaque fichier dans le répertoire source et le `yield` un par un. Cela permet de déplacer de grands nombres de fichiers sans surcharger la mémoire.
  - Exemple :
    ```python
    def file_generator(source_folder):
        for filename in os.listdir(source_folder):
            file_path = os.path.join(source_folder, filename)
            if os.path.isfile(file_path):
                yield file_path
    ```

### 2. Décorateurs

- **Intérêt** : Les décorateurs permettent d'étendre ou de modifier le comportement des fonctions de manière modulaire. Ils sont utiles pour ajouter des fonctionnalités comme la journalisation ou la mesure du temps.
- **Fonctionnement** : Un décorateur est une fonction qui prend une autre fonction en argument, puis retourne une nouvelle fonction améliorée.
- **Démonstration dans le programme** : 
  - `log_decorator` enregistre le début et la fin de l'exécution de `move_and_sort_files`, ce qui est utile pour le suivi et le débogage.
  - Exemple :
    ```python
    def log_decorator(func):
        def wrapper(*args, **kwargs):
            print(f"Function {func.__name__} started")
            result = func(*args, **kwargs)
            print(f"Function {func.__name__} finished")
            return result
        return wrapper
    ```

### 3. Fonctions Lambda, Filter et Map

- **Intérêt** :
  - Les fonctions lambda offrent une manière concise d'écrire de petites fonctions.
  - `filter` et `map` sont des fonctions de haut niveau qui opèrent sur des listes ou d'autres séquences de manière efficace.
- **Fonctionnement** :
  - Les fonctions lambda sont des fonctions anonymes définies en une seule ligne.
  - `filter` applique un test à chaque élément d'une séquence et retourne ceux qui le passent.
  - `map` applique une fonction à chaque élément d'une séquence.
- **Démonstration dans le programme** :
  - Utilisation de `filter` pour exclure les fichiers cachés et `map` pour construire les chemins complets des fichiers.
  - Exemple :
    ```python
    for filename in map(lambda f: os.path.join(destination_folder, f), 
                        filter(lambda f: not re.match(r'^\.', f), os.listdir(destination_folder))):
        # Traitement des fichiers
    ```

### 4. Expressions Régulières

- **Intérêt** : Les expressions régulières sont utilisées pour la correspondance de motifs dans les chaînes de caractères. Elles sont extrêmement utiles pour filtrer les fichiers selon des motifs de noms complexes.
- **Fonctionnement** : Utilise des motifs spéciaux pour correspondre à des séquences dans les chaînes de caractères.
- **Démonstration dans le programme** :
  - Utilisation des expressions régulières dans `filter` pour exclure les fichiers cachés.
  - Exemple :
    ```python
    filter(lambda f: not re.match(r'^\.', f), os.listdir(destination_folder))
    ```


