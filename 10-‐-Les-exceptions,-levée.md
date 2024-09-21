## Aide mémoire
Lever une exception se fait par appel à l'instruction `raise` :
```python
raise ValueError('un message d'erreur')
````

Vous trouverez la liste des exceptions sur [la page de la documentation des exceptions](https://docs.python.org/3/library/exceptions.html).

## Fichiers de travail
Pour les exercices de cet énoncé, vous allez travailler avec les fichiers suivants :
* `stage/media_utils.py`qui vous avez créé précédemment.

## Exercice
Nous allons dans un premier temps donner un comportement cohérent à notre fonction `to_minutes()` : elle ne doit faire le calcul que si les valeurs sont positives ou nulles. 

Commencez par modifier votre fonction pour qu’elle adopte ce comportement.

Comment le code appelant sait-il que le calcul n’a pas été fait ?