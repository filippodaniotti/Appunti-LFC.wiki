In questa pagina annotiamo e correggiamo tutte le imprecisioni che abbiamo trovato o ci sono state segnalate nella release 1.0.0 e che verranno certamente corrette in una futura release.

## Indice
* [Capitolo 3](#capitolo-3)
* [Capitolo 8](#capitolo-8)
* [Capitolo 9](#capitolo-9)
* [Appendice A](#appendice-A)
***
## Capitolo 3
* __Pagina 38__: quello in figura *NON È* un albero di derivazione, e l'impostazione della spiegazione è sbagliata; dal momento che vogliamo dimostrare che è possibile ottenere una medesima parola (_abac_) con due derivazione canonica, dobbiamo tracciare un albero di derivazione per ciascuna derivazione, come mostrato qui in figura:![p38](https://i.imgur.com/xYzqCUv.png)

* __Pagina 40__: al pari di prima, nemmeno questo è un albero di derivazione; tuttavia, quell'albero rappresenta delle diverse derivazioni possibili a partire da _S_, e in realtà a noi basta trovare una sola parola derivabile dal linguaggio, quindi la figura tutto sommato è utile, anche se naturalmente potrebbe essere sostituita da degli step di derivazione scritti in maniera più tradizionale:

S => aBS => aS => abA => aBa => aa

perché non tracciamo un albero di derivazione vero e proprio? ehm, diciamo che non ci poniamo il problema, dal momento che la professoressa non ha mai parlato di come tracciare un albero di derivazione per grammatiche dipendenti da contesto, e per la verità intuitivamente sembra non essere nemmeno possibile, applicando le regole degli alberi di derivazione finiremmo per ottenere un grafo.
***

## Capitolo 8
* __Pagina 174__: non proprio un errore, ma segnaliamo ugualmente: nell'automa raffigurato l'arco (5, 4) è etichettato *, mentre l'arco (6, 3) è etichettato +![slr1-edit](https://i.imgur.com/fF9nmdVm.png)
***

## Capitolo 9
* __Pagina 196__: nel paragrafo "Stato 4" il secondo item dello stato finale è R -> .L, non R -> .R ![p196-edit](https://i.imgur.com/UV7udj5l.png)
* __Pagina 197__: la riduzione ovviamente è R -> L, coerentemente al kernel dello stato ![p197-edit](https://i.imgur.com/gCdZF4Ul.png)
* __Pagine 212-218__: questi due esercizi sono il primo confusionario, e il secondo sbaglioto, per cui raccomandiamo di _non leggerli_; una soluzione corretta del secondo esercizio può essere trovatra [qui](https://github.com/filippodaniotti/Appunti-LFC/wiki/Esercizio-9.3.4,-questa-volta-anche-corretto)
***

## Appendice A
* __Pagina 293__: la figura A.6 è sbagliata, lo stato T_3 dovrebbe avere un self loop etichettato _a_:![es4-b-edit](https://i.imgur.com/EOACF3lm.png)
* __Pagina 294__: la tabella A.2 ha un errore: i first di S sono {a, b, c}![p194](https://i.imgur.com/nQKNLVI.png)
