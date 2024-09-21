## Fichiers de travail
Nous allons travailler sur une notion d’épisode plus *complexe*. Un épisode contiendra un titre, une durée et une information si il a été vu ou non.

Nous avons déjà vu un exemple de donnée structurée sous forme de liste dans le premier exercice.

Il s’agit d’un type de représentation de données que vous obtiendrez dans certains cas comme lors de la lecture de fichiers CSV ou l’interrogation de bases de données. Mais cette structure est « peu pratique ». Aussi, nous allons travailler sur des données structurées en dictionnaires.

Dans le module `pyflix.datasource` , lorsque la fonction  `get_season()` prends un paramètre qui est le nom (ou identifiant) d’un utilisateur, elle retourne la liste des épisodes sous cette structure de dictionnaire. La structure est alors la suivante :

```python
{"title": "The Conjugal Configuration",
 "duration": 20,
 "viewed": False}
```

Cette structure de données est proposée dans le fichier source `stage/exo_dict.py`.

## Prise en main des dictionnaires
Nous allons commencer par nous faire la main sur cette donnée. Recopiez cette donnée dans un shell intéractif ou un script de brouillon pour faire quelques actions :

Affichez le titre.
Modifiez son statut (il doit devenir « vu ») et affichez la donnée.

## Une fonction pour le statut
Un épisode non-vu possède la clef `viewed` associé à la valeur `False` ou ne possède pas cette clef. Essayez de déterminer comment gérer la situation.

Écrivez une fonction  `is_viewed(episode: dict)` qui prends un dictionnaire en paramètre et qui retourne `True` si l’épisode a été vu sinon `False`. N’hésitez pas à utiliser une approche *test-first* pour écrire cette fonction grâce aux données à disposition.

Voici 2 exemples de données (vu pour la première, non vu pour les deux autres) qui vous donnent les cas de test: 
```python
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": True}
episode_not_viewed_1 = {"title": "The Conjugal Configuration", "duration": 20, "viewed": False}
episode_not_viewed_2 = {"title": "The Conjugal Configuration", "duration": 20}
```