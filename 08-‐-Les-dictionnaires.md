## Fichiers de travail
Nous avons déjà vu un exemple de donnée structurée sous forme de liste dans un exercice précédent.

Il s’agit d’un type de représentation de données que vous obtiendrez dans certains cas comme lors de la lecture de fichiers CSV ou l’interrogation de bases de données. Mais cette structure est « peu pratique ». Aussi, nous allons travailler sur des données structurées en dictionnaires.

La structure de la donnée sera la suivante :

```python
{"title": "The Conjugal Configuration",
 "duration": 20,
 "viewed": 0}
```

## Prise en main des dictionnaires
Commencer par nous faire la main sur cette donnée. Recopiez cette donnée dans un shell intéractif ou un script de brouillon pour faire quelques actions :

Affichez le titre.
Modifiez son statut (il doit devenir « vu ») et affichez la donnée. Bien que le statut "vu/non vu" est un booléen, anticipez qu'il puisse être autre chose.

## Une fonction pour le statut
Un épisode non-vu possède la clef `viewed` associé à la valeur `False` ou ne possède pas cette clef. Essayez de déterminer comment gérer la situation.

Écrivez une fonction  `is_viewed(episode: dict)` qui prends un dictionnaire en paramètre et qui retourne `True` si l’épisode a été vu sinon `False`. N’hésitez pas à utiliser une approche *test-first* pour écrire cette fonction grâce aux données à disposition.

Voici 2 exemples de données (vu pour les deux premiers, non vu pour les suivants) qui vous donnent les cas de test: 
```python
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": True}
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 3}
episode_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 3, "viewed": False}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": False}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "viewed": 0}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20}
episode_not_viewed = {"title": "The Conjugal Configuration", "duration": 20, "year":2018}
```