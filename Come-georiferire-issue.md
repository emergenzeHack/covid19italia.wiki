# Come georiferire le issue
Ci sono alcune issue che hanno un campo "Posizione", come questa:
[https://github.com/emergenzeHack/covid19italia_segnalazioni/issues/332](https://github.com/emergenzeHack/covid19italia_segnalazioni/issues/332)

E finiscono nella mappa che c'è [qui](https://www.covid19italia.help/issues/)

Altre invece non ce l'hanno.

## Come trovare le coordinate di un luogo?
Prendiamo (questa segnalazione su Milano)https://github.com/emergenzeHack/covid19italia_segnalazioni/issues/334].

Si può usare (https://nominatim.openstreetmap.org/)[Nominatim].

In alto a destra c'è un tasto che si chiama "Show map bounds". Quando viene premuto, compare un rettangolo che contiene le coordinate. La riga più importante è "Last click".

Ci sono due numeri, separati da una virgola, sono latitudine e longitudine: nella issue, va cliccato il tasto ... in alto a destra, quindi "edit".
Si deve aggiungere una riga con scritto
Posizione: latitudine longitudine 0 0

Esempio:

![GIF come georiferire issue](https://raw.githubusercontent.com/emergenzeHack/covid19italia/master/_doc/come_georiferire_issue.gif)

 