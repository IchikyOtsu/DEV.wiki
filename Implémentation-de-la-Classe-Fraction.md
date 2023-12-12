#### Spécification et implémentation de la Classe
La classe `Fraction` a été conçue pour fournir une représentation rigoureuse des fractions en mathématiques. Pour plus de détails sur la spécification, veuillez consulter [Spécification et implémentation de la Classe Fractions](https://github.com/IchikyOtsu/DEV/blob/main/classeFraction.py).

#### Commentaires sur l'Implémentation
Voici quelques commentaires détaillés sur cette implémentation :

1. **Gestion des Dénominateurs Nuls** : 
   - La classe `Fraction` gère de manière proactive les dénominateurs nuls en levant une `ZeroDivisionError` si le dénominateur est zéro lors de l'initialisation d'une fraction. 

2. **Réduction Automatique des Fractions** : 
   - L'implémentation inclut une réduction automatique des fractions à leur forme la plus simple. Cela est réalisé en calculant le plus grand commun diviseur (PGCD) du numérateur et du dénominateur, et en les divisant ensuite par ce PGCD.

3. **Encapsulation et Propriétés** : 
   - La classe utilise l'encapsulation en définissant le numérateur et le dénominateur comme des propriétés privées. 

4. **Surcharge des Opérateurs** : 
   - La classe surcharge plusieurs opérateurs (`+`, `-`, `*`, `/`, `**`, etc.) pour permettre des opérations mathématiques entre les instances de `Fraction`. 

5. **Gestion des Types dans les Opérations** : 
   - Dans chaque méthode surchargée, il y a une vérification du type pour s'assurer que l'autre opérande est également une instance de `Fraction`. 

6. **Représentations Textuelles** : 
   - La méthode `__str__` fournit une représentation textuelle simplifiée de la fraction, et une méthode supplémentaire `as_mixed_number` est implémentée pour exprimer la fraction sous forme de nombre mixte. 

7. **Méthodes de Vérification des Propriétés des Fractions** : 
   - Des méthodes supplémentaires comme `is_zero`, `is_integer`, `is_proper`, `is_unit`, et `is_adjacent_to` sont fournies pour examiner différentes propriétés des fractions. 

#### Modifications : 
Commentaire du premier passage le 12-12-23 : 
* Si un cas de figure est géré par une exception, il ne doit pas être interdit par la précondition
* Tu n'as pas indiqué les exceptions dans tes specs
* Setter : Est-ce nécessaire/intéressant dans ce cadre-ci?
* Specs opérations : Ok, sauf truediv qui n'a pas la division par zéro dans la spec.
* Théorie : Revoir héritage et surcharge de méthodes.

1. Modification des spécification : 
* Dans `init` et autres, modification des spécification pour enlever les informations inutiles, comme les cas de figures gérée par une exception. Ajout des exception dans les specs. [Lien du commit](https://github.com/IchikyOtsu/DEV/commit/cbe7b41ff421bf6d75fc3cf86872a56e7908e003)

2. Suppression des setters : 
* Les setters ne sont pas nécessaire car cela peut mener à des états inconsistants, surtout si on décide de mettre un zero au dénominateur ou de mettre une fonction non réduite. [Lien du commit](https://github.com/IchikyOtsu/DEV/commit/6bf30bb2014cc8532cca3ed35bd9fe074f9f8034)



#### Ressources Complémentaires
- [Code classe fraction](https://github.com/IchikyOtsu/DEV/blob/main/classeFraction.py)
- [Main() et test de la classe](https://github.com/IchikyOtsu/DEV/blob/main/main.py)
