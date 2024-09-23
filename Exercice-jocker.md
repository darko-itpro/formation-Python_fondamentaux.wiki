Pour cet exercice, l’idéal est de créer un nouveau module.

Il me reste 7 épisodes de Big Bang Theory à regarder.

On va considérer que chaque épisode a une durée de 23 minutes.

### Première partie
Je souhaite savoir quelle sera la durée de ma soirée. Vous allez bien entendu écrire le code pour calculer cela, mais pour afficher le résultat, vous allez utiliser des chaines de caractères qui ont été préparées dans le module `pyflix.utils.templating`.

Importez ce module. Utilisez la constante `TIME_REMAINING` pour afficher cette durée.

### Seconde partie
Le module `pyflix.datasource` contient une fonction `get_start_time()` qui retourne l’heure de début de ma soirée. Si vous utilisez cette fonction avec la configuration par défaut (voir informations sur le module), la valeur retournée sera toujours `"20h01"`.

Utilisez cette valeur pour calculer l’heure de fin que vous afficherez grâce à la constante `END_HOUR` du module `pyflix.utils.templating`.

**Note** : ces valeurs n’entraineront pas de changement de jour.

### Si c’est trop facile…
Si l’exercice est trop facile, vous pouvez configurer la source de donnée pour qu’elle retourne des données nécessitant plus d’attention. Pour cela, voir la [[documentation du module|00-‐-Le-module-pyflix.datasource]]