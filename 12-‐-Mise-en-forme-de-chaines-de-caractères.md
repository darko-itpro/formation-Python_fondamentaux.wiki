## Rappels
Une donnée que nous allons gérer doit être *formatée* afin d’être présentée à l’utilisateur.
Ceci peut être réalisé par la méthode `format()` des chaines de caractères :
```py
pref_string = "Mon langage favori est {}"
print(pref_string.format(name))
```

Les accolades permettent de mettre en forme les données à afficher. Le microlangage étant assez complexe, je vous invite à consulter  [la documentation](https://docs.python.org/3.6/library/string.html#format-string-syntax)  pour les fonctionnalités exhaustives.
On retiendra les plus courantes :
* **{1}** permet d’afficher le second élément de la liste des données.
* **{:.2f}** permet d’afficher la donnée sous forme de réel avec deux chiffres après la virgule
* **{:10}** réserve 10 espaces pour afficher la donnée
* **{:10.2f}** réserve 10 espaces pour afficher un réel avec deux chiffres après la virgule
* **{1:10.2f}** réserve 10 espaces pour afficher sous forme de réel avec deux chiffres après la virgule le second élément de la liste des données

Python dispose également des *f-string* dont la syntaxe est la suivante :
```py
print(f"Mon langage favori est {name}")
```
Les fonctionnalités de mise en forme de la méthode `.format()` s’appliquent également aux f-string.

## Premier exercice
Un petit calcul de vitesse. J’ai parcouru **19, 7 mètres** en **6,892 secondes**. Affichez la vitesse avec son unité en imposant deux chiffres après le point décimal.

---
## Second exercice
Pour cet exercice, l’idéal est de créer un nouveau module.

Il me reste 7 épisodes de Big Bang Theory à regarder.

On va considérer que chaque épisode a une durée de 23 minutes.

### Première partie
Je souhaite savoir quelle sera la durée de ma soirée. Vous allez bien entendu écrire le code pour calculer cela, mais pour afficher le résultat, vous allez utiliser des chaines de caractères qui ont été préparées dans le module `pyflix.utils.templating`.

Importez ce module. Utilisez la constante `TIME_REMAINING` pour afficher cette durée.

### Seconde partie
Le module `pyflix.datasource` contient une fonction `get_start_time(test)` qui retourne l’heure de début de ma soirée. Si vous utilisez cette fonction avec l’argument `True`, la valeur retournée sera toujours `"20h01"`. Avec l’argument `False` ou sans argument, la valeur de l’heure retournée sera aléatoire.

Utilisez cette valeur pour calculer l’heure de fin que vous afficherez grâce à la constante `END_HOUR` du module `pyflix.utils.templating`.

**Note** : ces valeurs n’entraineront pas de changement de jour.

### Si c’est trop facile…
Si l’exercice est trop facile, vous pouvez configurer la source de donnée pour qu’elle retourne des données nécessitant plus d’attention. Pour cela, il faut faire appel à la fonction `