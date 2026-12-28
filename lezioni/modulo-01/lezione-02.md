---
site:
  hide_footer_links: true
  outline_maxdepth: 2
---
# Lezione 2 · Che cos'è un modello e cosa significa apprendere

*Parte I · Fondamenti di machine learning*\
*Modulo 1 · Introduzione e terminologia*

Nella [lezione 1](#l01-suggeritori) stavamo scrivendo a un amico per
darci appuntamento in biblioteca. Ci eravamo fermati a «La biblioteca
apre alle…». Volevamo scrivere *otto*, ma entrambi i suggeritori che
avevamo progettato su carta ci avevano proposto *nove*.

Il primo suggeritore doveva proporre sempre *nove* dopo *alle*.
Per fargli proporre *otto* avremmo dovuto cambiare la sua istruzione.

Il **secondo suggeritore** è il programma che scriveremo in Python.
Per ora ne eseguiamo le istruzioni su carta. Nei tre avvisi cerchiamo
le parole che seguono *alle*, contiamo quante volte compare ciascuna
e proponiamo la più frequente.

Ripartiamo dalla domanda con cui abbiamo concluso la lezione 1.
**Può cambiare la parola suggerita anche se il programma rimane
esattamente lo stesso?**

Per scoprirlo cambieremo una sola parola in uno degli avvisi da cui
il secondo suggeritore ha imparato. Questa prova ci aiuterà a capire
che cos'è un **modello** e come lo usa il programma per suggerire
una parola.

Anche questa volta bastano carta e penna. Prepariamo due foglietti
e riprendiamo il foglio degli appunti della lezione 1. Se non lo
abbiamo più, possiamo ricostruire in poche righe la parte che ci serve.

:::{figure} figure/lezione-02/preparazione.svg
:alt: A sinistra, il foglio piegato della lezione 1 mostra la tabella Dopo «alle», con 1 accanto a «otto» e 2 accanto a «nove». A destra ci sono due foglietti vuoti e una penna.

Per ora lasciamo i due foglietti in bianco. Uno servirà per i conteggi
degli avvisi originali della lezione 1, l'altro per quelli degli avvisi
aggiornati.
:::

(l02-avviso)=
## Un nuovo orario per il museo

Riapriamo il foglio che avevamo piegato e copriamo la parola *nove*
che avevamo aggiunto al messaggio. Per tutta la prova teniamo in
vista la frase incompleta e, subito sotto, le due istruzioni.

Se invece partiamo da un foglio nuovo, scriviamo in cima «La biblioteca
apre alle» e sottolineiamo *alle*. Sotto il messaggio ricopiamo le due
istruzioni mostrate nell'illustrazione seguente.

:::{figure} figure/lezione-02/messaggio-coperto.svg
:alt: In alto si legge «La biblioteca apre alle nove». In basso una striscia gialla copre «nove» e lascia visibile «alle» sottolineato. Primo suggeritore. Dopo «alle», suggerire sempre «nove». Secondo suggeritore. Suggerire la parola che negli avvisi segue più spesso «alle».

La striscia gialla copre solo la parola *nove* alla fine del messaggio.
Nell'istruzione del primo suggeritore, *nove* resta visibile.
:::

Il secondo suggeritore aveva esaminato tre avvisi sugli orari di
apertura della scuola, del museo e della piscina. Supponiamo ora che
il museo anticipi l'apertura dalle nove alle otto. Sostituiamo soltanto
il suo avviso. La scuola continua ad aprire alle otto e la piscina
alle nove.

:::{figure} figure/lezione-02/museo.svg
:alt: Due versioni dello stesso avviso. Prima si leggeva «Il museo apre alle nove». Ora si legge «Il museo apre alle otto». Gli orologi segnano rispettivamente le nove e le otto.

Il nuovo avviso prende il posto del precedente. Abbiamo ancora tre
avvisi in tutto, uno per ciascun luogo.
:::

Il nuovo orario del museo non ci dà alcun motivo per spostare
l'appuntamento in biblioteca. Per il secondo suggeritore, però,
è cambiata proprio la parola che deve contare, quella subito dopo
*alle*.

Se ripetessimo l'esperimento con gli avvisi aggiornati, quale parola
proporrebbe ciascun suggeritore? A margine del foglio, accanto a ogni
istruzione, annotiamo la parola che ci aspettiamo di ottenere.

(l02-conteggi)=
## Rifacciamo i conteggi

Nella lezione 1 avevamo fatto i conti una volta sola. Per proporre
una parola ci bastava poi consultare la tabella **Dopo «alle»**.
Vogliamo poter ripetere la prova sia con i vecchi conteggi sia con
quelli nuovi. Ecco a che cosa servono i due foglietti.

Su un foglietto scriviamo **Avvisi originali** e ricopiamo la tabella
**Dopo «alle»** della lezione 1. La scuola apriva alle *otto*,
il museo e la piscina alle *nove*. Nella colonna **Occorrenze**
avevamo quindi scritto 1 accanto a *otto* e 2 accanto a *nove*.

Sull'altro foglietto scriviamo **Avvisi aggiornati** e disegniamo la stessa
tabella. Nella colonna **Parola** riportiamo *otto* e *nove*.
Lasciamo per ora vuota la colonna **Occorrenze**.

:::{figure} figure/lezione-02/foglietti.svg
:alt: Sul foglietto «Avvisi originali» la tabella Dopo «alle» riporta 1 accanto a «otto» e 2 accanto a «nove». Sul foglietto «Avvisi aggiornati» la colonna Occorrenze è ancora vuota.

I titoli in cima ai foglietti ci serviranno per ricordare da quali
avvisi provengono i conteggi.
:::

Fermiamoci qui un momento. Il museo ha già cambiato orario. Se il
secondo suggeritore continuasse a usare la tabella degli avvisi
originali, quale parola proporrebbe?

Ancora *nove*. Il 2 è sempre accanto a *nove*. Quando scriviamo
il messaggio, il secondo suggeritore consulta la tabella che ha già
preparato. Per tenere conto del nuovo orario deve prima aggiornarla.

Mettiamo da parte il foglietto **Avvisi originali** e rifacciamo
il lavoro di [addestramento](#l01-apprendimento). Rileggiamo i tre
avvisi aggiornati, fermandoci ogni volta sulla parola che segue *alle*.

> La scuola apre alle otto.\
> Il museo apre alle otto.\
> La piscina apre alle nove.

Nell'avviso della scuola troviamo *otto*. Questa volta ritroviamo
*otto* anche nell'avviso del museo. Sul foglietto **Avvisi aggiornati**
scriviamo quindi 2 accanto a *otto*. Rimane solo l'avviso della
piscina, perciò scriviamo 1 accanto a *nove*.

:::{figure} figure/lezione-02/conteggi.svg
:alt: Negli avvisi della scuola e del museo dopo «alle» compare «otto», per un totale di due volte. Solo nell'avviso della piscina compare «nove» dopo «alle».

Con una sola sostituzione sono cambiati entrambi i conteggi. L'avviso
del museo prima contribuiva al conteggio di *nove* e ora contribuisce
a quello di *otto*.
:::

(l02-prova)=
## Lo stesso messaggio, due suggerimenti

Mettiamo via gli avvisi. Sul foglio, il messaggio è rimasto fermo
a «La biblioteca apre alle…». Controlliamo le due ipotesi che avevamo
annotato a margine.

Per il **primo suggeritore** i conteggi non servono. La sua istruzione
stabilisce che dopo *alle* deve proporre sempre *nove*, indipendentemente
dagli avvisi.

Per il **secondo suggeritore**, invece, confrontiamo i risultati
che otteniamo usando le due tabelle.

Negli avvisi originali, dopo *alle* troviamo *nove* due volte e
*otto* una sola volta. Il suggeritore propone quindi *nove*.

Negli avvisi aggiornati i conteggi si invertono. Ora è *otto* a
comparire due volte dopo *alle* e il suggeritore propone *otto*.

:::{figure} figure/lezione-02/scambio.svg
:alt: Il secondo suggeritore riceve sempre «alle». Con la tabella originale, otto 1 e nove 2, propone «nove». Con la tabella aggiornata, otto 2 e nove 1, propone «otto».

Entrambe le tabelle riguardano il secondo suggeritore. In ciascuna
tabella il cerchio indica il conteggio più alto.
:::

Il secondo suggeritore ha proposto prima *nove* e poi *otto*.
Eppure, in entrambe le prove abbiamo eseguito su carta le stesse
istruzioni del programma, scegliendo la parola che negli avvisi
seguiva più spesso *alle*.

Possiamo quindi rispondere alla domanda iniziale. **Il suggerimento
può cambiare anche se il programma rimane lo stesso.** A cambiare
sono stati i conteggi nella tabella che il secondo suggeritore
ha consultato.

(l02-modello)=
## Dove si trova il modello?

Prendiamo il foglietto **Avvisi aggiornati**. **Il modello del
secondo suggeritore è proprio la tabella che abbiamo compilato.**
Ci basta leggerla per sapere quali parole abbiamo trovato subito
dopo *alle* e quante volte è comparsa ciascuna.

:::{figure} figure/lezione-02/tabella-compilata.svg
:alt: Sul foglietto degli avvisi aggiornati, la tabella Dopo «alle» ha due colonne, Parola e Occorrenze. La prima riga riporta «otto» con 2 occorrenze, la seconda «nove» con 1.

Il 2 accanto a *otto* indica che in due dei tre avvisi aggiornati
abbiamo letto «alle otto».
:::

Un **modello** (*model*) descrive il legame fra ciò che sappiamo
e ciò che vogliamo prevedere. Qui conosciamo l'ultima parola del
messaggio, *alle*, e vogliamo prevedere la successiva.

:::{figure} figure/lezione-02/continuazioni.svg
:alt: Da «alle» partono due frecce. Una porta a «otto», che segue «alle» due volte negli avvisi aggiornati. L'altra porta a «nove», che la segue una volta.

Ogni freccia corrisponde a una riga della tabella e collega *alle*
a una possibile continuazione.
:::

Che cosa cambierebbe se ci fermassimo una parola prima, a
«La biblioteca apre…»? Ci servirebbe la tabella **Dopo «apre»**.
In tutti e tre gli avvisi aggiornati, subito dopo *apre* troviamo
*alle*. La tabella avrebbe quindi una sola riga, con *alle* nella
colonna **Parola** e 3 nella colonna **Occorrenze**.

La **struttura del modello** rimane la stessa. In entrambi i casi
abbiamo scelto di usare solo l'ultima parola del messaggio e di
contare quante volte compare ciascuna parola che la segue negli
avvisi. Possiamo quindi rappresentare la struttura con una tabella
vuota intitolata **Dopo [ultima parola]**.

:::{figure} figure/lezione-02/tabella-vuota.svg
:alt: In alto, la tabella vuota Dopo [ultima parola] con le colonne Parola e Occorrenze. Sotto, due tabelle con la stessa struttura. Dopo «alle» troviamo «otto» due volte e «nove» una volta. Dopo «apre» troviamo «alle» tre volte.

Al posto delle parole tra parentesi quadre inseriamo l'ultima
parola del messaggio. Le due colonne restano le stesse, anche
quando cambia il numero di righe.
:::

Torniamo a «La biblioteca apre alle…». Sul foglietto **Avvisi aggiornati**
la tabella **Dopo «alle»** è già completa. Lasciamola così com'è.

Avevamo scritto subito *otto* e *nove* perché conoscevamo già i tre
avvisi. La figura qui sotto mostra come si formano le due righe
man mano che si leggono gli avvisi.

L'avviso «La scuola apre alle otto» dà origine alla riga di *otto*,
con un conteggio di 1. Anche nell'avviso del museo troviamo *otto*.
Il conteggio sale a 2 e la riga resta una sola. Nell'avviso della
piscina troviamo una parola diversa, *nove*. Compare così la seconda
riga, con un conteggio di 1.

:::{figure} figure/lezione-02/struttura-modello.svg
:alt: Dopo l'avviso della scuola la tabella contiene una sola riga, «otto» con 1 occorrenza. Con l'avviso del museo il conteggio di «otto» sale a 2. Con l'avviso della piscina si aggiunge la riga «nove» con 1 occorrenza.

A destra vediamo la stessa tabella in tre momenti. A ogni passaggio
è evidenziato solo ciò che cambia.
:::

Le parole trovate subito dopo *alle* e i rispettivi conteggi sono
le **informazioni apprese** dai tre avvisi. La tabella compilata
è il **modello addestrato**.

Affianchiamo ora i foglietti **Avvisi originali** e **Avvisi aggiornati**.
Entrambi contengono la tabella **Dopo «alle»**. La struttura è
identica, ma con il nuovo orario del museo sono cambiati i conteggi.
I due foglietti mostrano due versioni dello stesso modello.

:::{figure} figure/lezione-02/versioni-modello.svg
:alt: A sinistra, con il museo che apre alle nove, la tabella Dopo «alle» del foglietto «Avvisi originali» riporta «otto» una volta e «nove» due volte. A destra, con il museo che apre alle otto, la tabella del foglietto «Avvisi aggiornati» riporta «otto» due volte e «nove» una volta.

L'avviso del museo è l'unico a cambiare. Il conteggio di *otto*
sale da 1 a 2 e quello di *nove* scende da 2 a 1.
:::

Fin qui abbiamo compilato la tabella a mano e poi l'abbiamo consultata
per scegliere la parola da suggerire. In molte applicazioni questi
due compiti sono affidati a **programmi separati**.

Il **programma di addestramento** costruisce il modello e lo salva
in un file. Il **programma di previsione** carica il modello da quel
file. Nel nostro esempio, basterebbe passare da un programma all'altro
la tabella **Dopo «alle»**. Per suggerire una parola, il programma
di previsione potrebbe consultarla senza rileggere gli avvisi.

Per semplicità, in questo primo esercizio scriveremo il secondo
suggeritore come **un unico programma Python con due funzioni
principali**. Una *funzione* è un gruppo di istruzioni che svolge
un compito preciso.

La **funzione di addestramento** leggerà gli avvisi e compilerà la
tabella con le parole trovate subito dopo *alle* e i rispettivi
conteggi. Per completare «La biblioteca apre alle…», la **funzione
di previsione** consulterà la tabella già pronta e proporrà la
parola con il conteggio più alto.

:::{figure} figure/lezione-02/programma-modello.svg
:alt: Il secondo suggeritore è un unico programma Python. La funzione di addestramento ricava dai tre avvisi aggiornati la tabella Dopo «alle», con 2 occorrenze di «otto» e 1 di «nove». Per completare «La biblioteca apre alle…», la funzione di previsione consulta la tabella e propone «otto».

In questo esercizio le due funzioni in blu fanno parte dello stesso
programma. La tabella in verde è il modello. Possiamo riutilizzarla
per ogni messaggio che termina con *alle*.
:::

Nelle due prove abbiamo seguito le stesse istruzioni con due tabelle
diverse. Proviamo a fare il contrario. Teniamo la tabella degli
avvisi aggiornati e cambiamo una sola istruzione.

Chiediamo al programma di mostrare entrambe le parole sulla tastiera,
una accanto all'altra, con la più frequente a sinistra. La tabella
contiene già tutto ciò che serve. **Possiamo cambiare il programma
senza addestrare di nuovo il modello.**

:::{figure} figure/lezione-02/tastiera.svg
:alt: Due tastiere mostrano lo stesso messaggio e usano la stessa tabella. La prima propone soltanto «otto». Sulla seconda compaiono insieme «otto» a sinistra e «nove» a destra.

La stessa tabella permette di proporre solo *otto* oppure di
offrire una scelta fra *otto* e *nove*.
:::

Negli avvisi aggiornati *otto* segue *alle* più spesso di *nove*.
Per questo consideriamo *otto* la continuazione più probabile.
Con una sola parola di partenza e due conteggi abbiamo fatto un primo
passo verso un **modello linguistico** (*language model*), che usa il
testo già scritto per stimare quanto sia probabile ciascuna continuazione.

(l02-apprendere)=
## Che cosa significa apprendere?

Con gli avvisi aggiornati, il secondo suggeritore ha proposto
proprio la parola che volevamo scrivere, *otto*. Possiamo dire
che ha imparato a che ora apre la biblioteca?

No. Nessuno dei tre avvisi parla della biblioteca. Per conoscere
l'orario effettivo potremmo consultare il sito della biblioteca.

Il suggeritore ha imparato che negli avvisi aggiornati, dopo *alle*,
compare più spesso *otto* che *nove*. Ha poi usato questa informazione
per completare il messaggio al nostro amico. È in questo senso che
parliamo di **apprendimento**. Dagli esempi il suggeritore ricava
informazioni che gli permettono di fare una previsione anche su una
frase che incontra per la prima volta.

Anche per la [rete neurale della lezione 1](#l01-profondita) possiamo
distinguere la **struttura del modello** dalle **informazioni apprese**.
Quando progettiamo la struttura della rete, per esempio, scegliamo
quanti strati usare e quanti neuroni mettere in ciascuno strato.

Nel secondo suggeritore, le informazioni apprese sono le parole
trovate dopo *alle* e i rispettivi conteggi. In una rete neurale
sono i valori dei **parametri**, i numeri che regolano i calcoli
dei neuroni.

Quando costruiremo la rete neurale di MiniLLM, scriveremo anche
il codice per addestrarla. Ricordiamo l'avviso «La scuola apre
alle otto». Avevamo nascosto *otto* e la rete aveva proposto
*nove*. Useremo errori di previsione come questo per correggere
i parametri un po' alla volta.

Conserviamo intanto i foglietti **Avvisi originali** e **Avvisi
aggiornati**. Nella lezione 9 inizieremo a scrivere in Python il
secondo suggeritore. Per verificare la funzione di addestramento,
confronteremo le tabelle che produce con quelle compilate a mano.

Nella lezione 10 aggiungeremo la funzione di previsione allo stesso
programma, così potremo seguire l'intero esempio in un solo file
Python. Vedremo come usare i conteggi per stimare la probabilità
di ciascuna continuazione e scegliere la parola da suggerire.

(l02-autoverifica)=
## Autoverifica · Un quarto avviso

Prima di concludere, proviamo a ripetere l'esperimento con un esempio
in più. Ripartiamo dagli **avvisi aggiornati**, quelli in cui la scuola
e il museo aprono alle otto e la piscina alle nove. Aggiungiamo un
quarto avviso.

> La farmacia apre alle otto.

Lasciamo intatti i foglietti **Avvisi originali** e **Avvisi aggiornati**.
Per questa prova usiamo un angolo libero del foglio degli appunti.
Il messaggio da completare è sempre «La biblioteca apre alle…».
Come all'inizio, il suggeritore propone una sola parola, quella
più frequente dopo *alle*.

1. Quali numeri scriveremo accanto a *otto* e a *nove* nella tabella
   ricavata dai quattro avvisi?
2. Quale parola proporrà il secondo suggeritore con la tabella dei tre
   avvisi aggiornati? E con quella dei quattro avvisi?
3. Se potessimo vedere soltanto la parola proposta sulla tastiera,
   sapremmo dire se il suggeritore ha imparato anche dall'avviso
   della farmacia? Come si potrebbe controllare?

:::{tip} Soluzioni ragionate
:class: dropdown

1. Scriveremo 3 accanto a *otto* e 1 accanto a *nove*. La farmacia si
   aggiunge alla scuola e al museo. Solo la piscina apre alle nove.
2. Il suggeritore proporrà *otto* in entrambe le prove. Dopo *alle*
   troviamo *otto* due volte nei tre avvisi e tre volte nei quattro
   avvisi. In entrambi i casi *nove* compare una volta sola.
3. Dalla sola parola suggerita non possiamo capirlo. Possiamo però
   controllare il [conteggio di *otto*](#l02-conteggi). Se il programma
   ha contato anche l'avviso della farmacia, troveremo 3 anziché 2.
   Il modello è cambiato anche se per questo messaggio la previsione
   è rimasta la stessa.
:::

:::{note} Letture facoltative
:class: dropdown

- Nella figura 1.3 di [*Understanding Deep Learning*](https://udlbook.github.io/udlbook/),
  Simon J. D. Prince mostra come stimare l'altezza di un bambino a
  partire dall'età. È un altro esempio di come si possa ricavare una
  previsione dalle osservazioni raccolte.
- Nella figura 3.1 di [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/ed3book_aug26.pdf#page=80),
  Dan Jurafsky e James H. Martin mostrano una tabella in cui ogni riga
  corrisponde a una diversa parola di partenza. Per ritrovare l'idea
  della nostra tabella basta seguire la riga di *i* fino alla colonna
  di *want*. Il numero in quella casella indica quante volte *want*
  compare subito dopo *i*.
:::

## Nella prossima lezione · Dati, esempi e obiettivi

Finora ci siamo concentrati sul modello e su come il suggeritore lo
utilizza per fare una previsione. Nella prossima lezione ci occuperemo
invece dei dati che utilizziamo per addestrarlo.

Vedremo, in particolare, come si costruisce un **esempio di
addestramento** a partire da un testo.

Prendiamo l'avviso «La scuola apre alle otto». Se vogliamo insegnare
al suggeritore a prevedere la parola che segue *alle*, dobbiamo
distinguere due informazioni.

- *alle* è la parola che forniamo al suggeritore per fare la previsione.
- *otto* è la risposta attesa, perché nell'avviso è proprio questa
  la parola che segue *alle*.

Insieme, queste due informazioni costituiscono un esempio di
addestramento.

Vedremo poi come organizzare una raccolta di questi esempi, che in
inglese prende il nome di *dataset*.
