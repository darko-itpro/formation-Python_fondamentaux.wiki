Après la mise en production, nous avons découvert qu'il pouvait y avoir deux structures de données pour un épisode **non vu** :

```python
episode_not_viewed = ["The new Project", 1, 98, 0]
episode_not_viewed = ['Installing the softwares', 2, 42]
```

La première contient un entier représentant le nombre de vus en quatrième position et le second n’a que 3 valeurs. Le problème vient de sources de données différentes.

Si vous utilisez cette seconde donnée avec votre fonction, elle lèvera une exception.

Une représentation de données sous forme de liste est obtenue dans certains cas comme lors de la lecture de fichiers CSV ou l’interrogation de bases de données. Mais cette structure est « peu pratique ». Aussi, nous allons travailler sur des données structurées en dictionnaires. La donnée a été chargée sous forme de liste par un parser qui connait la source et la transformera en dictionnaire.

La structure de la donnée sera la suivante :

```python
{"title": "The Conjugal Configuration",
 "duration": 20,
 "viewed": False}
```

## Une fonction pour le statut
Nous allons remplacer la fonction précédente. Dans le cadre de la formation où vous souhaitez garder les exercices précédents, renommez votre module et fichier de tests.

Un épisode non-vu possède la clef `viewed` associé à la valeur `False` ou ne possède pas cette clef.

Écrivez une fonction  `is_viewed(episode: dict)` qui prends un dictionnaire en paramètre et qui retourne `True` si l’épisode a été vu sinon `False`. N’hésitez pas à utiliser une approche *test-first* pour écrire cette fonction grâce aux données à disposition.

Voici un exemple de données (vu pour les trois premiers, non vu pour les suivants) qui vous donnent les cas de test: 
```python
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": True}
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 3}
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 3, "year":2018}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": False}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 0}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "year":2018}
```