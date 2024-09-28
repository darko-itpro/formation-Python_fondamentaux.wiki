Soit les chaines de caractères :
```python
"Le 18 novembre, il a fait 12°C."
"À 12h39, il a fait 9°C au nord du village."
"Cet été du 12 au 20 juillet, il a fait 24°C quand nous étions tous les 4 à la plage."
```

## Exercice 1
Écrivez une fonction utilisant les regex pour extraire dans chaque chaine la température.

## Exercice 2
Dans le module `demos.myhome`, vous avez une fonction `confort(temperature:int)` qui retourne un mot pour qualifier la température passée en argument ("bon", "chaud" ou "froid").

Utilisez cette fonction pour remplacer les température dans le texte ci-dessous par le mot adapté. Par exemple, `"À 12h39, il a fait 9°C au nord du village."` doit retourner `"À 12h39, il a fait froid au nord du village."`.

```python
"Lorsqu'il fait 12°C, je me couvre. Mais pendant les vacances, il a fait 26°C certains jours. Mais aujourd'hui, il a fait 22°C, nous en avons profité pour sortir un peu"
```

## Si il y a besoin d'aide…
<details>
<summary>Consultez l'indice</summary>
Vous devez utiliser la fonction `re.sub` en fournissant une fonction pour le remplacement. La fonction prends en paramètre un match-object et retourne une chaine de caractères.
</details>
