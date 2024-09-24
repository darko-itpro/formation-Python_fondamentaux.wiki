Rappel sur le modèle objet que nous utiliserons.

```mermaid
classDiagram
    direction LR
    class TvShow{
        +str name
        -Episode[*] episodes
        +add_episode(title, number, season_number, duration, year)
    }
    TvShow "1" --> "*" Episode : "Est composé de"
    Episode: +str title
    Episode: +int number
    Episode: +int season_number
    Episode: +int duration=None
    Episode: +int year=None
```