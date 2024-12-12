Pour ces exercices, vous n'êtes pas tenus de maitriser les motifs des RegEx. Il vous est proposé le motif suivant pour une information de température :

`"[0-9]+ ?°C"`

Vous disposez dans le module `demos.myhome` d'une fonction `confort(temperature:int) -> str` qui, pour une température en Degré Celcius donnée retourne une chaine de caractères qualifiant cette température ("bon", "froid", "chaud").

Écrivez un script qui convertit les chaines de ce type :

`"Il fait 23°C."`

en :

`"Il fait chaud."`