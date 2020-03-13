### Meccanismo

Ogni compilazione di un modulo di Covid19Italia genera - dopo circa 30 secondi - una nuova Issue [qui](https://github.com/emergenzeHack/covid19italia_segnalazioni/issues). 

A queste Issue vengono applicate diverse etichette per descriverne la natura e lo stato di approvazione (che ne determina la pubblicazione finale sul sito, sui bollettini, su Twitter, sui canali e bot Telegram,..).

Questo permette a tutti di poter collaborare alla classificazione, moderazione e **verifica** comunitaria delle segnalazioni. È disponibile uno storico di tutte le modifiche, operazioni e moderazioni su ogni singola Issue.

Basta un account su GitHub e un browser web, nessuna conoscenza o strumento informatico è richiesto.

### Struttura

Le segnalazioni devono mantenere questa struttura:

```
<pre><yamldata>

Campo1: Valore del campo1
Campo2: Valore del campo2

</yamldata></pre>
```

Prestate attenzione alle seguenti convenzioni, quando modificate il contenuto di una Issue:

1. I campi che vanno su più righe vanno delimitati da un `'`. Esempio:

```
Descrizione: 'Il contenuto di questo campo
va su più
righe
'
Campo2: Questo campo invece è su una sola riga
```

Attenzione: Sui campi su più righe, `'` è usato per delimitare il contenuto di un campo quindi non può essere usato con la normale funzione di apostrofo all'interno. Per poter usare `'` letteralmente, e non come delimitatore, utilizzare `\'`

2. Il titolo dell'Issue diventa il titolo della segnalazione sul sito frontale.

3. Le modifiche (inclusa la pubblicazione/depubblicazione) appaiono sul sito finale dopo massimo 15 minuti. Usate <kbd>CTRL</kbd>+<kbd>F5</kbd> oppure la modalità navigazione in anonimo se non vedete cambiamenti. Se dopo queste operazioni ancora le cose non vi tornano procedente ad aprire Issue riportando il problema. Le Issue sui moduli (campi, struttura, dati mancanti) vanno aperte su [covid19italia_forms](https://github.com/emergenzeHack/covid19italia_form/issues).

4. Se avete bisogno di cambiare le Label che vengono preassegnate alle Issue, aprite una Issue.

5. Non rimuovete la Label "form", ci aiuta ad investigare l'origine delle segnalazioni.

6. Attualmente non accettiamo segnalazioni riguardo ricerca scientifica (https://github.com/emergenzeHack/covid19italia_segnalazioni/issues/315#issuecomment-598456738)