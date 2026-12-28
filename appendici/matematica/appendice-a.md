# A · Conteggi e probabilità

Come si passa da due tacche sul foglio alla frase «dopo `a` è più probabile
vedere `b`»? Qui useremo sempre lo stesso testo, `abacaba`.
Le sezioni si possono leggere separatamente, per poi
[tornare alla previsione](#inferenza-a).

(a-conteggi)=
## A.1 · Dalle osservazioni ai conteggi

Un'**osservazione** è un singolo caso che abbiamo registrato. Questa volta
il caso è una coppia di lettere vicine. Contiamo anche le coppie che si
sovrappongono. La `b` in seconda posizione chiude `ab` e apre `ba`.

:::{figure} figure/appendice-a/tacche.svg
:alt: Le sei coppie ab, ba, ac, ca, ab e ba sono raggruppate per tipo. Due ab, due ba, una ac e una ca.

Ogni tacca corrisponde a una finestra del testo. Sommando le tacche ritroviamo tutte e sei le finestre.
:::

Il **conteggio** o **frequenza assoluta** è il numero di volte in cui
osserviamo un certo evento. Indichiamolo con $N$. Tra parentesi scriviamo
quello che vogliamo contare. Per esempio $N(ab)=2$ significa che troviamo
due volte una `a` seguita immediatamente da `b`.

**Un altro esempio.** In `aaaa` quante volte compare `aa`? Spostiamo
la finestra di un solo posto per volta. Le posizioni di partenza sono
tre, quindi il conteggio è tre.

(a-condizione)=
## A.2 · Quali casi contano?

Una **frazione** indica quante parti di un totale stiamo considerando.
Il numero sopra la linea, il *numeratore*, conta i casi di interesse.
Quello sotto, il *denominatore*, conta tutti i casi ammessi dalla domanda.
Dividendo il primo per il secondo otteniamo la **frequenza relativa**.

:::{figure} figure/appendice-a/filtro.svg
:alt: Fra tutte le sei finestre ci sono due ab. Se guardiamo solo le tre finestre che iniziano per a, due finiscono per b.

Le due finestre `ab` restano le stesse. Cambia l'insieme in cui le cerchiamo.
:::

«Quante delle coppie sono `ab`?» prende in considerazione tutte le finestre,
quindi otteniamo $\frac{2}{6}$. «Ho già visto `a`. Quanto spesso segue `b`?»
restringe i casi alle finestre che cominciano con `a`. È una domanda
**condizionata** a ciò che abbiamo già osservato.

Per indicare la nostra stima della probabilità usiamo $\widehat P$.
La barretta verticale si legge «dato che». La lettera da prevedere è a sinistra,
quella nota a destra. Nel nostro esempio le sole coppie che iniziano per `a`
sono `ab` e `ac`.

$$
\widehat P(b\mid a)
  = \frac{N(ab)}{N(ab)+N(ac)}
  = \frac{2}{2+1}
  = \frac{2}{3}.
$$ (eq-a-probabilita-condizionata)

L'ultima `a` del testo non ha una lettera successiva osservata, quindi
non entra nel denominatore. Se nei dati comparisse anche `aa`, occorrerebbe
includerne il conteggio e aggiungere `a` fra le risposte possibili.

**E se invertiamo la domanda?** Dopo `b` troviamo `a` in entrambi i casi.
Otteniamo $\widehat P(a\mid b)=2/2=1$. L'ordine nella coppia conta.

(a-probabilita)=
## A.3 · Leggere le probabilità

Una **probabilità** è un numero tra zero e uno. Nel modello, zero assegna
nessuna possibilità a un esito, uno gli assegna la certezza.
Questi valori descrivono le ipotesi del modello. Anche un evento mai visto
in un campione piccolo può accadere nel testo successivo.

In MiniLLM usiamo le frequenze relative per stimare le probabilità.
Dividere due per tre dà $0{,}666\ldots$ e dividere uno per tre dà
$0{,}333\ldots$. Per ottenere la **percentuale** moltiplichiamo per cento.
Il simbolo $\approx$ indica un valore arrotondato.

:::{figure} figure/appendice-a/parti.svg
:alt: Un nastro diviso in tre parti uguali assegna due terzi a b e un terzo a c, circa 66,67 per cento e 33,33 per cento.

La lunghezza di ogni tratto rappresenta la parte della probabilità assegnata alla lettera.
:::

$$
\widehat P(b\mid a)\approx 66{,}67\%,\qquad
\widehat P(c\mid a)\approx 33{,}33\%.
$$ (eq-a-percentuali)

L'elenco delle probabilità dei possibili esiti si chiama **distribuzione**.
Prima di arrotondare, controlliamo che la somma valga uno.

$$
\frac{2}{3}+\frac{1}{3}=\frac{3}{3}=1.
$$ (eq-a-somma-probabilita)

Se scegliamo sempre la lettera più probabile, a parità di contesto otterremo
sempre `b`. Se invece immaginiamo di pescare un biglietto da un sacchetto
con due `b` e una `c`, anche `c` può uscire. Rimettere il biglietto nel sacchetto
prima di ogni estrazione mantiene le stesse probabilità.

[Ritorno alla decisione di MiniLLM nel passo 0.1](#inferenza-a).

(a-parita)=
## A.4 · Parità e dati mancanti

Confrontiamo le righe apprese da `abaca` e da `a`. Il programma risponde `?`
in entrambi i casi. La tabella permette di distinguerli.

:::{figure} figure/appendice-a/parita.svg
:alt: Con abaca ciascuna risposta ha un caso su due. Con a non ci sono coppie osservate e il totale è zero.

A sinistra abbiamo osservazioni in equilibrio. A destra la riga è vuota.
:::

In `abaca` abbiamo $1/(1+1)=1/2$ per ciascuna lettera. La distribuzione è
definita e la regola di scelta si astiene per parità. In `a` il totale
è zero. Dividere per zero è un'operazione **non definita**. Per assegnare
una probabilità in questo caso servirebbe un'ipotesi aggiuntiva.

**Verifica autonoma.** Che cosa cambia con `acabaca`? Quanto vale il
denominatore? Qual è la probabilità stimata per `b` e quale lettera
sceglie MiniLLM?

:::{tip} Soluzione
:class: dropdown
Le tre coppie pertinenti sono `ac`, `ab`, `ac`. La stima per `b` è
$1/3$. La lettera più frequente è `c`.
:::

[Ritorno all'esperimento sui dati del passo 0.1](#cambia-dati).
