---
site:
  hide_footer_links: true
  outline_maxdepth: 2
---
# Lezione 1 · Intelligenza artificiale, machine learning e deep learning

*Parte I · Fondamenti di machine learning*\
*Modulo 1 · Introduzione e terminologia*

Nella [presentazione del corso](#parte-1) ci siamo proposti di costruire
un suggeritore di parole simile a quello della tastiera del telefono.
Il nostro suggeritore sarà un **programma**, cioè una serie di istruzioni
che il computer eseguirà. Ma se siamo noi a dirgli che cosa fare,
**che cosa gli resta da imparare?**

Proveremo a rispondere progettando due versioni del suggeritore.
In una sceglieremo noi la parola da proporre. Nell'altra lasceremo
che il computer la scelga in base ad alcuni esempi. Vedremo in che
senso il secondo suggeritore impara e che cosa ha in comune con le
reti neurali che useremo per costruire MiniLLM.

Per ora saremo noi a eseguire, con carta e penna, le istruzioni dei
due suggeritori. Più avanti scriveremo le istruzioni del secondo
suggeritore in Python, un linguaggio di programmazione. A quel punto
sarà il computer a eseguirle.

Per questa prima lezione non occorre saper programmare né aver già
studiato l'intelligenza artificiale.

(l01-messaggio)=
## La parola che manca

Stiamo scrivendo a un amico per metterci d'accordo sull'ora in cui
trovarci in biblioteca. Vogliamo mandargli il messaggio «La biblioteca
apre alle otto». Ci fermiamo un momento prima di scrivere *otto*.

Noi abbiamo già in mente la frase intera. Il suggeritore, invece, deve
provare a indovinare quale parola stiamo per scrivere. Per cominciare
gli daremo un solo indizio, l'ultima parola che abbiamo digitato.

:::{figure} figure/lezione-01/messaggio.svg
:alt: Nel messaggio si legge «La biblioteca apre alle». Delle quattro parole, soltanto «alle» viene passata al suggeritore.

Sul telefono rimane visibile tutto il messaggio. Per scegliere la parola
successiva, entrambi i suggeritori potranno usare soltanto *alle*.
:::

In cima al foglio scriviamo «La biblioteca apre alle». Lasciamo un po'
di spazio per la parola che manca e sottolineiamo *alle*.

Copriamo con una mano le prime tre parole, «La biblioteca apre».
Ora anche noi vediamo soltanto *alle*. A questo punto *otto*, *nove*
e *dieci* sembrano tutte continuazioni possibili. Come si fa a scegliere?

(l01-suggeritori)=
## Due modi di scegliere

Togliamo la mano dal foglio. Per il primo suggeritore decidiamo noi
la parola da proporre. Sotto il messaggio scriviamo **Primo suggeritore**
e, nella riga successiva, l'istruzione che dovrà seguire.

> Dopo «alle», suggerire sempre «nove».

Perché proprio *nove*? È una scelta arbitraria. Avremmo potuto
scrivere *otto* con la stessa facilità.

Per una parola sola è un lavoro da poco. Se però volessimo dare un
suggerimento anche dopo *buon*, *grazie*, *domani* e migliaia di altre
parole, come faremmo a decidere ogni volta quale seguito proporre?

Per il secondo suggeritore proviamo a sfruttare frasi che qualcuno
ha già scritto. Riprendiamo i tre avvisi sugli orari di apertura che
abbiamo letto nella presentazione. Se in quegli avvisi una parola segue
spesso *alle*, forse sarà una buona candidata anche nel nostro messaggio.

Più sotto, sullo stesso foglio, scriviamo **Secondo suggeritore**
e annotiamo la sua istruzione.

> Suggerire la parola che negli avvisi segue più spesso «alle».

Come facciamo a scoprire qual è questa parola? Proviamo a svolgere
su carta il lavoro che più avanti affideremo al computer.

:::{figure} ../../figure/comuni/avvisi.svg
:alt: La scuola apre alle otto. Il museo apre alle nove. La piscina apre alle nove.

Gli avvisi sono le tre frasi complete da cui imparare. Il messaggio
sulla biblioteca è la frase da completare e va tenuto a parte.
:::

Sotto le due istruzioni scriviamo **Dagli avvisi**. Cominciamo dalla
scuola. Nell'avviso «La scuola apre alle otto» la parola subito dopo
*alle* è *otto*. Scriviamo quindi *scuola → otto*.

Facciamo lo stesso per il museo e per la piscina, dedicando una riga
a ciascun avviso. Se ritroviamo una parola che abbiamo già annotato,
scriviamola di nuovo. Fra poco ci servirà sapere quante volte compare.

:::{figure} figure/lezione-01/appunti-elenco.svg
:alt: In cima al foglio c'è «La biblioteca apre alle», con «alle» sottolineato. Seguono le istruzioni dei due suggeritori. Sotto «Dagli avvisi» si leggono le tre coppie scuola e otto, museo e nove, piscina e nove.

Per ogni avviso, a sinistra della freccia abbiamo scritto il nome
del luogo e a destra la parola che segue *alle*.
:::

Se gli avvisi fossero cento, sarebbe scomodo rileggere tutto l'elenco
ogni volta che digitiamo *alle*. Facciamo il conto una volta sola e
conserviamo il risultato sul foglio.

Sotto l'elenco disegniamo una tabella con il titolo **Dopo «alle»**
e due colonne.

- Nella colonna **Parola** scriviamo una sola volta ciascuna parola
  trovata dopo *alle*.
- Nella colonna **Occorrenze** scriviamo quante volte quella parola
  compare a destra delle frecce. In questo modo evitiamo di contare
  anche il *nove* che abbiamo scritto nell'istruzione del primo suggeritore.

Una volta compilata la tabella, i nostri appunti dovrebbero assomigliare
a quelli mostrati qui sotto.

:::{figure} figure/lezione-01/appunti-tabella.svg
:alt: Sotto l'elenco dei tre avvisi è stata aggiunta la tabella «Dopo alle». Nella colonna «Occorrenze» si legge 1 accanto a «otto» e 2 accanto a «nove».

Nell'elenco ci sono tre righe, una per avviso. Nella tabella ne
bastano due, una per ciascuna parola diversa.
:::

Accanto a *otto* abbiamo scritto 1 perché abbiamo trovato questa
parola soltanto nell'avviso della scuola. Accanto a *nove* abbiamo
scritto 2 perché l'abbiamo trovata sia nell'avviso del museo sia in
quello della piscina.

Torniamo al messaggio che abbiamo scritto in cima al foglio,
«La biblioteca apre alle». Nessuno dei tre avvisi parla della biblioteca.
Come fa allora il secondo suggeritore a scegliere la parola da aggiungere?

Guardiamo la parola che abbiamo sottolineato, *alle*. È l'unica parte
del messaggio che il suggeritore riceve. Per scegliere come proseguire,
gli basta confrontare i due conteggi della tabella. Dopo *alle* ha
trovato *nove* due volte e *otto* una volta sola. Scriviamo quindi
*nove* nello spazio che avevamo lasciato libero.

:::{figure} figure/lezione-01/appunti-completamento.svg
:alt: Prima, sul foglio si legge «La biblioteca apre alle», con «alle» sottolineato. Dopo, nello spazio lasciato libero, compare «nove» evidenziato in verde.

Abbiamo lasciato sottolineata la parola *alle* per ricordare quale
indizio ha ricevuto il suggeritore. Lo sfondo verde evidenzia *nove*,
la parola che ha proposto.
:::

(l01-apprendimento)=
## Che cosa ha imparato il secondo suggeritore?

Entrambi i suggeritori hanno proposto *nove*. Se guardassimo soltanto
la tastiera, i due ci sembrerebbero identici. Rileggiamo le istruzioni
sul foglio per capire che cosa li distingue.

:::{figure} figure/lezione-01/due-suggeritori.svg
:alt: Nel primo suggeritore «nove» è già nell'istruzione. Il secondo trova «otto» una volta e «nove» due volte dopo «alle». Anche il secondo propone «nove».

Nel primo caso si può sapere quale parola uscirà leggendo la sola
istruzione. Nel secondo occorre conoscere anche il risultato del conteggio.
:::

Torniamo alla domanda con cui abbiamo aperto la lezione. **Se siamo noi
a dire al computer che cosa fare, che cosa gli resta da imparare?**

Nel **primo suggeritore** siamo stati noi a scegliere la parola *nove*,
scrivendola direttamente nelle istruzioni del programma.

Per il **secondo suggeritore**, invece, abbiamo stabilito soltanto il
criterio con cui scegliere la parola da proporre. Sarà il suggeritore
stesso, esaminando i tre avvisi, a scoprire che dopo *alle* compare
più spesso *nove* che *otto*.

Mettiamo per un attimo da parte i tre avvisi e pieghiamo il foglio
in modo da vedere soltanto la tabella **Dopo «alle»**.

:::{figure} figure/lezione-01/appunti-piegati.svg
:alt: La parte superiore del foglio è ripiegata all'indietro. Resta visibile la tabella «Dopo alle», con 1 accanto a «otto» e 2 accanto a «nove».

La piega nasconde l'elenco dei luoghi. Restano visibili le due parole
che seguono *alle* e i rispettivi conteggi.
:::

**Possiamo ancora dire quale parola proporrà il secondo suggeritore?**

Sì. Dalla tabella leggiamo che dopo *alle* abbiamo trovato *otto*
una volta e *nove* due volte. Al suggeritore bastano questi conteggi
per proporre *nove* anche in una frase nuova come quella sulla biblioteca.

È un primo esempio di **apprendimento automatico**, in inglese
*machine learning*. L'idea è ricavare dagli esempi informazioni utili
per affrontare casi nuovi. Nel nostro esercizio si distinguono bene
due momenti.

- Quando il suggeritore esamina gli avvisi e ricava i conteggi, sta
  imparando dagli esempi. Questa fase si chiama **addestramento** (*training*).
- Quando scriviamo il messaggio, il suggeritore usa i conteggi per
  fare una **previsione**. Prova cioè ad anticipare la parola che
  scriveremo.

In questo caso il suggeritore ha fatto bene i conti, eppure ha
sbagliato la previsione. Volevamo scrivere *otto* e sulla tastiera
è comparso *nove*. La parola più frequente negli avvisi può essere
diversa da quella che abbiamo in mente.

Resta poi una domanda a cui i tre avvisi non possono rispondere.
A che ora apre davvero la biblioteca? Per accertarlo servirebbe una
fonte che ne riporti gli orari, per esempio il sito della biblioteca.

(l01-intelligenza)=
## Intelligenza artificiale e apprendimento automatico

Prevedere quale parola verrà scritta è uno dei problemi di cui si occupa
l'**intelligenza artificiale** (IA, in inglese *artificial intelligence*,
AI). È il campo dell'informatica che studia come far svolgere ai computer
compiti che richiedono capacità tipicamente umane, come riconoscere una
voce, tradurre un testo o pianificare un viaggio.

L'**apprendimento automatico** (*machine learning*) è uno dei rami
dell'intelligenza artificiale. Studia come permettere ai computer di
imparare dagli esempi.

Ma un sistema di intelligenza artificiale deve necessariamente imparare
dagli esempi per svolgere il proprio compito?

Non sempre. Per trovare le coincidenze più rapide, per esempio, un
programma può consultare gli orari ferroviari e applicare alcune
regole prestabilite, senza aver mai esaminato un viaggio passato.

Anche in questo caso il programma utilizza dei dati. Qual è allora la
differenza fra *consultare dei dati* e *imparare dai dati*?

Immaginiamo di voler raggiungere la biblioteca in treno sabato mattina.
Il nostro treno dovrebbe arrivare ogni giorno alle 8:00. Supponiamo di
aver annotato a che ora è arrivato davvero negli ultimi cinque giorni.

| Giorno | Arrivo effettivo |
|---|---|
| Lunedì | 8:10 |
| Martedì | 8:00 |
| Mercoledì | 8:10 |
| Giovedì | 8:10 |
| Venerdì | 8:00 |

Proviamo a porre al programma due domande usando la stessa tabella.

**A che ora è arrivato il treno mercoledì?**

Il programma cerca la riga di mercoledì e legge *8:10*. La risposta
è già nella tabella. Non occorre alcun apprendimento.

**A che ora arriverà il treno sabato?**

La tabella si ferma a venerdì. Per sabato possiamo provare a fare
una previsione con lo stesso criterio del nostro suggeritore. Negli
avvisi cercavamo la parola che seguiva più spesso *alle*. Qui cerchiamo
l'orario di arrivo più frequente.

Il programma conta due arrivi alle 8:00 e tre alle 8:10. Anche questa
volta risponde *8:10*. Per mercoledì ha letto un orario già registrato.
Per sabato ha previsto dieci minuti di ritardo e potrebbe sbagliarsi.

:::{figure} figure/lezione-01/orari-treno.svg
:alt: Dal registro degli arrivi partono due percorsi. A sinistra si legge la riga di mercoledì, con arrivo alle 8:10. A destra si contano tutti gli arrivi, due alle 8:00 e tre alle 8:10. Per sabato si prevede l'orario più frequente, le 8:10.

La risposta è la stessa. Per mercoledì abbiamo un dato osservato,
per sabato una previsione che potrebbe rivelarsi sbagliata.
:::

È qui che ritroviamo il principio dell'apprendimento automatico.
Il programma ha ricavato dai cinque esempi un'informazione utile,
l'orario di arrivo più frequente, e l'ha usata per fare una previsione
su un caso nuovo, il viaggio di sabato.

Ma esistono diversi modi di imparare dagli esempi. Torniamo al nostro
suggeritore per scoprirne un altro.

(l01-profondita)=
## Reti neurali e apprendimento profondo

Per completare «La biblioteca apre alle…», il secondo suggeritore
ha confrontato i conteggi di *otto* e *nove*. Nella parte II
useremo una **rete neurale** (*neural network*) per scegliere la parola
successiva. Una rete neurale è formata da piccole unità di calcolo
collegate fra loro. Ogni unità si chiama **neurone artificiale**.

Anche alla rete comunicheremo soltanto l'ultima parola digitata.
Sul foglio ci bastava sottolinearla. Come possiamo indicarla alla
rete, che lavora con i numeri?

Scriviamo in ordine alfabetico le nove parole diverse dei tre avvisi,
tutte in minuscolo. Insieme formano il **vocabolario** della nostra
rete. Accanto a ogni parola disegniamo una casella. Per riempirla
chiediamoci **«È questa l'ultima parola del messaggio che stiamo
scrivendo?»** Mettiamo **1** per «sì» e **0** per «no».

Cominciamo a scrivere il messaggio e fermiamoci a «La biblioteca».
La parola *biblioteca* non compare nei tre avvisi, quindi non ha una
casella in cui mettere l'1. Per questa prima versione decidiamo che
il suggeritore non proponga nulla quando l'ultima parola digitata
manca dal vocabolario.

Appena scriviamo *apre*, possiamo di nuovo chiedere un suggerimento.
Mettiamo 1 accanto ad *apre* e 0 nelle altre otto caselle. Quando
digitiamo *alle*, l'1 si sposta accanto ad *alle*. La parola *apre*
è ancora nel messaggio, ma la sua casella torna a 0 perché *apre*
non è più l'ultima parola.

:::{figure} figure/lezione-01/caselle.svg
:alt: Due colonne mostrano lo stesso messaggio in due momenti. Per «La biblioteca apre» l'1 è nella seconda casella, accanto ad «apre». Per «La biblioteca apre alle» è nella prima, accanto ad «alle». In ciascuna colonna le altre otto caselle contengono 0.

L'elenco delle parole viene dai tre avvisi. Le due colonne mostrano
come cambiano le caselle mentre scriviamo il messaggio sulla biblioteca.
:::

A ogni previsione la rete riceve una sola colonna di nove numeri.
Poiché le caselle sono sempre nello stesso ordine, basta la
**posizione dell'1** per distinguere una parola dall'altra.
Un 1 nella prima casella indica *alle*, nella seconda *apre* e così via.

Se leggiamo la colonna *Poi* dell'illustrazione dall'alto verso il basso
e scriviamo i nove numeri in fila, otteniamo la sequenza `100000000`.
L'1 al primo posto ci dice che l'ultima parola digitata è *alle*.

Come si passa da questi numeri a un suggerimento? Nella rete i neuroni
sono organizzati in gruppi chiamati **strati** (*layers*). I neuroni
del primo strato ricevono i nove numeri delle caselle. Ciascun neurone
li combina e restituisce un numero.

I risultati di uno strato servono per i calcoli del successivo.

Anche nell'ultimo strato, chiamato *strato di uscita*, ciascun neurone
restituisce un numero. Nel nostro esempio questo strato avrà
**nove neuroni**, uno per ogni parola del vocabolario. Interpretiamo
il numero prodotto da ciascun neurone come il **punteggio** assegnato
alla parola corrispondente.

Il suggeritore propone la parola con il punteggio più alto.

Chiamiamo **larghezza** di uno strato il numero di neuroni che lo
compongono. La larghezza può variare da uno strato all'altro. Nelle
due reti qui sotto abbiamo scelto tre neuroni per ciascuno degli
*strati intermedi*, quelli che precedono lo strato di uscita.

:::{figure} figure/lezione-01/strati.svg
:alt: Entrambe le reti ricevono la sequenza 100000000 per «alle». La prima ha uno strato intermedio di tre neuroni, la seconda ne ha tre con tre neuroni ciascuno. In entrambe, i nove neuroni di uscita assegnano un punteggio a ciascuna delle nove parole. Il punteggio più alto va a «nove», 7 nella prima rete e 6 nella seconda.

Ogni cerchio rappresenta un neurone. Le frecce indicano il passaggio
di un'intera colonna di numeri allo strato successivo. Con i punteggi
scelti per l'esempio, *nove* ottiene il punteggio più alto in entrambe
le reti, come si vede nelle righe evidenziate in verde.
:::

Per misurare la **profondità** della rete contiamo gli strati di
neuroni, a partire dal primo che elabora i nove numeri in ingresso.
La prima rete ha due strati, uno intermedio e uno di uscita. La
seconda è più profonda perché ne ha quattro, tre intermedi e uno
di uscita.

Quando usiamo reti neurali con molti strati per imparare dagli esempi,
parliamo di **apprendimento profondo** (*deep learning*).

Come possiamo insegnare alla rete a prevedere la parola successiva?

Riprendiamo l'avviso «La scuola apre alle otto». Poiché conosciamo
già la frase completa, possiamo nascondere l'ultima parola e chiedere
alla rete di provare a indovinarla.

L'ultima parola rimasta è *alle*. Per comunicarla alla rete usiamo
le stesse nove caselle del messaggio sulla biblioteca. Come nella
colonna *Poi* dell'illustrazione, mettiamo 1 accanto ad *alle* e 0
in tutte le altre caselle.

Supponiamo che la rete assegni il punteggio più alto a *nove*.
Confrontando il suggerimento con la parola che abbiamo nascosto,
*otto*, ci accorgiamo che la previsione è sbagliata.

Come possiamo migliorare la previsione?

Per eseguire i propri calcoli, i neuroni utilizzano, oltre ai numeri
che ricevono, altri numeri chiamati **parametri**. Il programma di
addestramento usa l'errore commesso dalla rete per correggere questi
parametri, cercando di rendere più probabile il suggerimento *otto*.

Se ripetiamo la prova, i numeri nelle nove caselle rimangono identici.
I punteggi, però, possono cambiare perché abbiamo modificato i
parametri della rete.

Proviamo ora ad addestrarla anche con l'avviso del museo, «Il museo
apre alle nove». Questa volta la parola da prevedere è *nove*.

Qui incontriamo un problema. Come può la rete imparare a suggerire
*otto* per la scuola e *nove* per il museo se in entrambi i casi
riceve soltanto *alle*?

Terminato l'addestramento, la rete produrrà gli stessi punteggi per
entrambe le frasi. Anche aggiungendo altri strati, continuerà a
mancarle un'informazione essenziale, il luogo di cui stiamo parlando.

:::{figure} figure/lezione-01/scuola-museo.svg
:alt: Per completare «La scuola apre alle…» e «Il museo apre alle…» la rete riceve ogni volta la sequenza 100000000, che indica «alle». Il suggeritore propone «nove» per entrambe le frasi. Nell'avviso della scuola la parola nascosta è «otto», in quello del museo è «nove».

In questo esempio il suggeritore indovina solo l'orario del museo.
Se proponesse *otto* per entrambe le frasi, indovinerebbe solo
quello della scuola.
:::

Per superare questo limite dovremo permetterle di tenere conto anche
delle parole precedenti. Vedremo come nella parte III.

(l01-prova)=
## Autoverifica · I due suggeritori a confronto

Prima di concludere la lezione, facciamo un breve esercizio per
verificare che sia tutto chiaro. Mettiamo per un momento da parte
la rete neurale e riprendiamo i due suggeritori che abbiamo progettato
su carta all'inizio. Questa volta il messaggio da completare è
«La riunione inizia…».

Per il primo suggeritore fissiamo la regola di proporre sempre *lunedì*
dopo *inizia*. Il secondo conta le parole che seguono *inizia* nei tre
messaggi qui sotto e propone la più frequente.

> Il corso inizia lunedì.\
> Il torneo inizia martedì.\
> La mostra inizia martedì.

1. Quale giorno proporrà ciascun suggeritore? Come si arriva a questa
   conclusione?
2. Se al posto di «La riunione inizia…» scrivessimo «La conferenza
   inizia…», il secondo suggeritore cambierebbe la propria previsione?
   Perché?
3. Uno dei due ha imparato dagli esempi. È sufficiente per dire che usa
   il *deep learning*?
4. La riunione è già segnata in calendario. Un terzo programma legge
   il giorno dell'appuntamento e lo inserisce nel messaggio. In che cosa
   differisce il suo procedimento da quello del secondo suggeritore?

:::{tip} Soluzioni ragionate
:class: dropdown

1. Il primo propone *lunedì* perché lo abbiamo stabilito noi. Il secondo
   propone *martedì*, che segue *inizia* in due messaggi su tre.
   Per ricostruire il confronto si può tornare ai [due suggeritori](#l01-suggeritori).
2. No. In entrambe le frasi il secondo suggeritore riceve soltanto
   l'ultima parola, *inizia*. Usa quindi gli stessi conteggi e propone
   *martedì* anche per la conferenza. È lo stesso limite che abbiamo
   osservato con gli avvisi della scuola e del museo.
3. No. Il secondo suggeritore impara contando le parole. È un esempio
   di *machine learning* che funziona senza una [rete con molti strati](#l01-profondita).
4. Il terzo programma legge un'informazione registrata proprio per
   quella riunione. Il secondo prova a prevedere una parola osservando
   altri messaggi. È la stessa differenza che abbiamo incontrato fra
   [consultare gli orari e prevedere un ritardo](#l01-intelligenza).
:::

:::{note} Letture facoltative
:class: dropdown

- L'[introduzione a *Dive into Deep Learning*](https://d2l.ai/chapter_introduction/index.html)
  di Aston Zhang e coautori parte da un negozio online per spiegare
  quando diventa difficile scrivere a mano tutte le regole.
- Nel primo capitolo di [*Understanding Deep Learning*](https://udlbook.github.io/udlbook/),
  Simon J. D. Prince chiarisce fin dai primi paragrafi il rapporto fra
  intelligenza artificiale, apprendimento automatico e reti profonde.
- François Fleuret, in [*Learning from data*, § 1.1](https://fleuret.org/public/lbdl.pdf#page=12)
  di *The Little Book of Deep Learning*, usa la lettura di una targa
  per distinguere ciò che si osserva da ciò che si vuole prevedere.
  Per ora basta il primo esempio.
:::

## Nella prossima lezione · Il programma e il modello

Torniamo al messaggio con cui abbiamo iniziato la lezione,
«La biblioteca apre alle…». Entrambi i suggeritori avevano proposto
*nove*, sebbene fossero arrivati a questa scelta in modi diversi.

Riprendiamo il foglio su cui avevamo scritto le istruzioni dei due
suggeritori e compilato la tabella **Dopo «alle»**.

Nella prossima lezione cambieremo soltanto l'orario di apertura del
museo e rifaremo i conteggi. Lasceremo invariati sia il messaggio
sulla biblioteca sia le istruzioni dei due suggeritori.

Ci interessa soprattutto il secondo suggeritore, il programma che
usa la tabella per scegliere la parola da proporre.

**Può cambiare la parola suggerita anche se il programma rimane
esattamente lo stesso?**

Rispondere a questa domanda ci aiuterà a capire che cos'è un
*modello linguistico* e come lo usa il secondo suggeritore.
