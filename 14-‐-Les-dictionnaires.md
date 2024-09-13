## Fichiers de travail
Pour les exercices de cet énoncé, vous allez travailler avec les fichiers suivants :
* `stage/exo_dict.py`qui vous est fourni.

Nous allons travailler sur une notion d’épisode plus *complexe*. Un épisode contiendra un titre, une durée et une information si il a été vu ou non.

Nous avons déjà vu un exemple de donnée structurée sous forme de liste dans le premier exercice.

Il s’agit d’un type de représentation de données que vous obtiendrez dans certains cas comme lors de la lecture de fichiers CSV ou l’interrogation de bases de données. Mais cette structure est « peu pratique ». Aussi, nous allons travailler sur des données structurées en dictionnaires.

Dans le module `pyflix.datasource` , lorsque la fonction  `get_season()` prends un paramètre qui est le nom (ou identifiant) d’un utilisateur, elle retourne la liste des épisodes sous cette structure de dictionnaire. La structure sera alors la suivante :

```python
{"title": "The Conjugal Configuration",
 "duration": 20,
 "viewed": False}
```

Cette structure de données est proposée dans le fichier source `stage/exo_dict.py`.

## Prise en main des dictionnaires
Nous allons commencer par nous faire la main sur cette donnée. Vous avez plusieurs versions dans le fichier `stage/exo_dict.py` : épisode vu et non vu.

Affichez le titre de `episode_not_viewed_1`.
Modifiez son statut (il doit devenir « vu ») et affichez la donnée.

## Une fonction pour le statut
Un épisode non-vu possède de manière aléatoire la clef `viewed` à `False` ou ne la possède pas (cas de `episode_not_viewed_2`). Essayez de déterminer comment gérer la situation.

Écrivez une fonction  `is_viewed(episode: dict)` qui prends un dictionnaire en paramètre et qui retourne `True` si l’épisode a été vu sinon `False`. N’hésitez pas à utiliser une approche *test-first* pour écrire cette fonction grâce aux données à disposition.