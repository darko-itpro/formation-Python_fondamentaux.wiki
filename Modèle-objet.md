Rappel sur le modèle objet que nous utiliserons.

```mermaid
classDiagram
    direction LR
    class TvShow{
        +name : str
        -episodes : Episode[*] 
        +add_episode(title, number, season_number, duration, year)
    }
    class Episode{
        +title : str
        +number : int
        +season_number : int
        +duration=None : int
        +year=None : int
    }
    TvShow "1" --> "*" Episode : "Est composé de"

```