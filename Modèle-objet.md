# Rappel sur le modèle objet que nous utiliserons.

```mermaid
classDiagram
    direction LR
    class TvShow{
        +name : str
        -episodes : Episode[*] 
        +add_episode(title, season_number, number, duration, year)
    }
    class Episode{
        +title : str
        +number : int
        +season_number : int
        +duration=None : int
        +year=None : int
    }
    TvShow "1" --> "*" Episode : "Contient"

```

Pour alimenter ce modèle avec des données, vous disposez d'une fonction `pyflix.datasource.load_show(name=None)` dans la bibliothèque `pyschoollib`. Vous pouvez l'utiliser de la manière suivante :

```python
import pyflix.datasource as ds

for episode_data in ds.load_show():
    pass
```

La donnée `episode_data` est un N-uplet contenant :
 - le nom de la série
 - le titre de l'épisode
 - le numéro de la saison de l'épisode
 - le numéro de l'épisode
 - la durée de l'épisode
 - l'année de diffusion de l'épisode

Vous pouvez fournir un argument à `name` qui doit être un nom de série et donc filtrer sur cette série. Vous pouvez obtenir la liste des séries connues par `pyflix.datasource.get_shows_names()`.