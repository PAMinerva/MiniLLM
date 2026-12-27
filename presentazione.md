---
site:
  hide_footer_links: true
  outline_maxdepth: 2
---
# Presentazione del corso

Questo tutorial è dedicato a chi vuole capire come funzionano i
**modelli linguistici** e imparare a costruirne uno da zero.

Quando si fa una domanda a un assistente come ChatGPT, è un modello
linguistico a elaborare il messaggio e a generare il testo della
risposta. Sullo schermo la frase prende forma un po' alla volta.
Come fa il modello a scegliere, di volta in volta, quale parola
aggiungere? E come ha imparato a farlo?

Per seguire il corso non occorre aver già studiato l'intelligenza
artificiale. Cominceremo cercando di capire come sia possibile
insegnare a un programma a svolgere un compito senza dovergli
indicare esplicitamente come comportarsi in ogni possibile situazione.
Scopriremo, per esempio, come un programma possa imparare a completare
una frase analizzando i testi che gli abbiamo fornito.

Alla fine del percorso sapremo costruire un modello con cui conversare,
insegnargli a seguire istruzioni e valutare quanto siano affidabili
le sue risposte.

## Il modello che costruiremo

Per vedere da vicino come si genera una risposta, costruiremo un
modello linguistico e scriveremo il programma che lo usa. Nei primi
esempi il modello stimerà la probabilità di ogni possibile parola
successiva. Il programma userà queste stime per scegliere quale
parola aggiungere al testo.

Useremo **Python**, un linguaggio di programmazione che ci permetterà
di tradurre in poche righe di codice i primi ragionamenti che faremo
insieme su carta.

Parlando di modelli linguistici si incontra spesso la sigla **LLM**.
Viene dall'inglese *Large Language Model* e significa
*modello linguistico di grandi dimensioni*. Per capire come funziona
un modello di questo tipo, ne riprodurremo i meccanismi su scala
ridotta. Potremo così seguire sul nostro computer anche un singolo
calcolo. È per questa ragione che chiameremo il nostro modello
**MiniLLM**.

(come-crescera-minillm)=
## Come crescerà MiniLLM

Per capire come MiniLLM possa generare intere frasi, partiremo da
un compito più semplice. Costruiremo un suggeritore di parole simile
a quello della tastiera del telefono.

Quando si accetta un suggerimento della tastiera, la parola appena
aggiunta entra a far parte della frase. Il suggeritore può quindi
tenerne conto per scegliere la parola successiva. Vedremo come
automatizzare questo procedimento per generare frasi intere.

Per passare da una frase a una conversazione ci servirà qualcosa
in più. Supponiamo di aver appena ricevuto una risposta da MiniLLM
e di scrivergli «Me lo spieghi con parole più semplici?». A che cosa
si riferisce quel *lo*? Per capirlo, il modello dovrà tener conto
della risposta precedente. Poi dovrà trovare un altro modo di
spiegare la stessa cosa.

A volte, però, rileggere i messaggi non basta. Immaginiamo di
annotare ogni sera in un foglio di calcolo le ore dedicate allo
studio. La domenica sera apriamo la chat e chiediamo a MiniLLM
«Ho studiato di più questa settimana o la scorsa? E di quanto?».

Le date e le ore che servono per fare il confronto sono nel foglio
di calcolo. Potremmo copiare nel messaggio le righe della tabella
relative alle ultime due settimane. Ma visto che i dati sono già
in un file, non sarebbe più comodo allegarlo direttamente al messaggio?

Per farlo, costruiremo un'applicazione che chiameremo **assistente AI**.
Ne faranno parte la chat, il modello linguistico **MiniLLM** e una
serie di strumenti. In base alla richiesta ricevuta, MiniLLM potrà
indicare quali strumenti usare.

Nel nostro esempio ne useremo due. Quando inviamo la domanda con il
file allegato, MiniLLM chiede di leggere le righe della tabella
relative alle ultime due settimane. L'assistente usa il primo
strumento, un lettore di file Excel, per aprire il foglio e passare
a MiniLLM le date e le ore di studio.

In base alle date, MiniLLM indica quali ore sommare per ciascuna
settimana. A eseguire le somme e a calcolare la differenza fra i
due totali è il secondo strumento, la calcolatrice.

Una volta ricevuti i risultati, MiniLLM formula la risposta e
l'assistente la mostra in chat. Se dal foglio risultano 12 ore di
studio la scorsa settimana e 15 questa settimana, MiniLLM potrà
rispondere «Questa settimana hai studiato tre ore in più».

## Che cosa studieremo

Il percorso è diviso in **quindici parti**. Lavoreremo sempre su
MiniLLM. Ogni volta che gli affideremo un compito nuovo, partiremo
da quello che sa già fare per capire che cosa gli manca.

Quella che segue è una panoramica. Nelle singole lezioni spiegheremo
con calma i termini meno familiari, un esempio alla volta.

(parte-1)=
### I · Fondamenti di machine learning

Cominceremo dalle basi dell'intelligenza artificiale. In particolare,
vedremo come un programma può imparare dagli esempi a fare previsioni.
È il principio del **machine learning**, o *apprendimento automatico*.

Riprendiamo il [suggeritore di parole](#come-crescera-minillm) di cui
abbiamo parlato all'inizio. Da quali esempi potrebbe imparare a
scegliere la parola successiva?

Lo costruiremo in Python e gli daremo tre brevi avvisi sugli orari
di apertura.

:::{figure} figure/presentazione-avvisi.svg
:alt: La scuola apre alle otto. Il museo apre alle nove. La piscina apre alle nove.

Questi avvisi saranno i nostri **dati di addestramento**, cioè
gli esempi da cui il suggeritore imparerà.
:::

Immaginiamo di aver digitato «La biblioteca apre alle…» e di voler
scrivere *otto*. Che cosa proporrà il suggeritore? Per ora terrà
conto solo dell'ultima parola digitata, *alle*, e cercherà quella
che la segue più spesso nei tre avvisi.

:::{figure} figure/presentazione-suggerimento.svg
:alt: Dopo «alle» compare «otto» una volta, nell'avviso della scuola, e «nove» due volte, negli avvisi del museo e della piscina. Il suggerimento è «La biblioteca apre alle nove», con «nove» in verde.

Nessuno dei tre avvisi dice a che ora apre la biblioteca.
Il suggeritore proporrà comunque *nove*, perché è la parola
che segue *alle* in due avvisi su tre.
:::

(parte-2)=
### II · Reti neurali e deep learning

Nella parte I il nostro suggeritore sceglieva la parola che compariva
più spesso dopo l'ultima parola digitata. Ora, per fare questa
previsione, userà una **rete neurale**.

È un modello formato da *neuroni artificiali*, cioè piccole unità
di calcolo collegate fra loro. Li disporremo in gruppi chiamati *strati*.
I risultati di uno strato serviranno per i calcoli del successivo.

L'ultimo strato assegnerà un punteggio a ogni parola del
*vocabolario* del modello (l'insieme di tutte le parole che il
modello conosce). Il suggeritore proporrà quella con il
punteggio più alto.

Come imparerà la rete ad assegnare questi punteggi? Riprendiamo
l'avviso «La scuola apre alle otto». Mostriamo alla rete soltanto
la parola *alle* e chiediamole di prevedere quella successiva.
Sappiamo che, in questo avviso, la parola da prevedere è *otto*.
Se la rete assegna più punti a *nove*, usiamo l'errore per regolare
i suoi **parametri**, cioè i numeri che guidano i calcoli dei neuroni.

È così che, un esempio alla volta, **addestriamo** la rete. Quando
la rete ha molti strati, parliamo di **deep learning**, o
*apprendimento profondo*. Faremo i conti prima a mano e poi con
**PyTorch**, una libreria per Python.

C'è però un limite. In tutti e tre gli avvisi la rete vede
esattamente la stessa parola, *alle*. Come potrebbe distinguere
la scuola dal museo o dalla piscina? Nella parte III vedremo come
permetterle di tener conto anche delle parole precedenti.

(parte-3)=
### III · Tokenizzazione e modelli linguistici

Vedremo come trasformare una frase in numeri che la rete possa
usare nei suoi calcoli. Il primo passo è la **tokenizzazione**.
Dividiamo il testo in piccole unità, i **token**, che possono
essere lettere, parti di parole o parole intere.

Nella parte II, per semplicità, abbiamo immaginato un vocabolario
di sole parole intere. Nel **vocabolario** di MiniLLM ogni voce
è un token e ha un numero che la identifica.

Prima di addestrare MiniLLM, analizzeremo i testi per stabilire
come dividerli in token. Potremo unire token brevi per formarne
di più lunghi. I token di partenza e quelli nuovi formeranno
insieme il vocabolario del modello.

:::{figure} figure/l01-token.svg
:alt: La frase «La biblioteca apre alle» è divisa in quattro token nella prima riga e in cinque nella seconda, dove «biblioteca» è divisa in «bibli» e «oteca».

Ogni casella rappresenta un token. Poiché MiniLLM ne genera uno
alla volta, nella prima riga gli basta un passo per scrivere
*biblioteca*. Nella seconda deve generare prima *bibli* e poi *oteca*.
:::

A ogni previsione l'ultimo strato della rete assegna un punteggio
a **ciascun token del vocabolario**. Il numero che identifica un
token resta fisso. Il suo punteggio dipende dal testo già letto.

Il [suggeritore di parole della parte I](#parte-1) proponeva *nove*
basandosi soltanto su *alle*. Ripeteremo la prova con i token,
usando solo l'ultimo per prevedere il successivo.

Per usare anche le parole precedenti costruiremo una **rete neurale
ricorrente**. Ogni volta che legge un token, la rete aggiorna una
serie di numeri che riassume ciò che ha letto fin lì. Così, quando
legge *alle*, può ancora distinguere «La scuola apre alle…»
da «Il museo apre alle…».

(parte-4)=
### IV · Attenzione e Transformer

Nel riassumere una frase, la rete ricorrente può perdere un dettaglio
importante. Per questo costruiremo un altro tipo di rete neurale,
il **Transformer**. Grazie a un meccanismo chiamato **attenzione**,
può tornare sui singoli token già letti e dare più peso a quelli
utili per la previsione.

In «Il gatto di mia sorella *dorme*» e «I gatti di mia sorella
*dormono*» il verbo cambia anche se le tre parole che lo precedono
sono identiche. Seguiremo i calcoli dell'attenzione per capire come
la differenza fra *gatto* e *gatti* possa guidare la scelta del verbo.

(parte-5)=
### V · Preparazione dei dati e pretraining

Nella parte II abbiamo addestrato una piccola rete neurale usando
l'avviso della scuola. Per quell'esercizio abbiamo scelto una rete
così semplice da poter seguire i calcoli a mano e capire come
impara dai propri errori.

Il Transformer che abbiamo costruito nella parte IV è la rete
neurale di MiniLLM. Per addestrarlo useremo lo stesso metodo,
partendo da parametri nuovi. Questa fase, in cui MiniLLM impara
a prevedere il token successivo, si chiama **pretraining**, o
*addestramento di base*.

Supponiamo di avere dieci racconti. Ne useremo otto per addestrare
MiniLLM e terremo da parte gli altri due per metterlo alla prova.
Prima di cominciare controlleremo che nessun racconto compaia in
entrambi i gruppi.

In uno degli otto racconti leggiamo «I gatti di mia sorella dormono».
Per semplicità, qui ogni parola è un token. Copriamo l'ultima parola
con un dito. MiniLLM vede solo «I gatti di mia sorella…» e prova
a completare la frase.

:::{figure} figure/presentazione-pretraining.svg
:alt: MiniLLM legge «I gatti di mia sorella» con l'ultima parola coperta. Propone «dorme». La frase nel racconto è «I gatti di mia sorella dormono».

MiniLLM propone *dorme*. Sollevando il dito scopriamo che l'autore
ha scritto *dormono*.
:::

Il programma di addestramento ha il testo completo. Può quindi
confrontare la previsione con la parola nascosta e usare l'errore
per regolare i parametri della rete.

Se a fine addestramento MiniLLM completa quella stessa frase con
*dormono*, potrebbe averla imparata a memoria. Ecco perché abbiamo
tenuto da parte due racconti. Ci serviranno per verificare se sa
applicare quello che ha imparato anche a frasi che non ha mai visto.
Questa capacità si chiama **generalizzazione**.

(parte-6)=
### VI · Valutazione e interpretabilità

Con i testi tenuti da parte verificheremo se MiniLLM sa applicare
a frasi nuove quello che ha imparato. Dopo «I cani…», MiniLLM
ritiene più probabile *abbaia* o *abbaiano*? Confronteremo le
probabilità che assegna alle due forme del verbo e ripeteremo
la prova con «I cani del vicino…».

Capire come le diverse parti della rete contribuiscono a una
previsione è l'obiettivo dell'**interpretabilità**. Disattiveremo
una parte alla volta e ripeteremo la prova. Se gli errori aumentano,
avremo un indizio sul ruolo di quella parte nella scelta del verbo.

(parte-7)=
### VII · Fine-tuning e istruzioni

Finora abbiamo addestrato MiniLLM a completare un testo. Come
possiamo insegnargli a rispondere alle richieste che gli scriviamo
in chat?

Supponiamo di inviargli l'avviso «L'accesso è consentito a partire
dalle ore otto» e di chiedergli «Puoi riscriverlo in parole più
semplici?». Una richiesta come questa si chiama **istruzione**.
Una buona risposta sarebbe «Puoi entrare dalle otto».

Anche in chat MiniLLM genera un token alla volta. Per insegnargli
a seguire le istruzioni, ripartiremo dai parametri appresi durante
il *pretraining*. Questo ulteriore addestramento si chiama
**fine-tuning**. Per ogni richiesta prepareremo una possibile
risposta. Il programma di addestramento confronterà le previsioni
di MiniLLM con i token di quella risposta e userà gli errori per
regolare i parametri della rete.

Costruiremo la prima versione della chat del nostro **assistente AI**.
Per provarla, chiederemo a MiniLLM di semplificare un avviso che
non ha mai visto.

Per usare MiniLLM anche fuori dalla chat, scriveremo un **server
locale**. Il server riceverà i messaggi inviati da altri programmi
sullo stesso computer e restituirà le risposte di MiniLLM.

(parte-8)=
### VIII · Inferenza e memoria

Ora che possiamo scrivere a MiniLLM, misureremo quanto tempo impiega
a rispondere e quanta memoria usa. Chiamiamo **inferenza** il lavoro
che il modello già addestrato svolge per generare la risposta.

Riprendiamo la risposta «Puoi entrare dalle otto» e supponiamo che
ogni parola sia un token. Per scegliere *dalle*, il Transformer di
MiniLLM elabora la richiesta di semplificare l'avviso e le parole
«Puoi entrare». Se non conserviamo i risultati dei calcoli, per
scegliere *otto* il Transformer deve rielaborare da capo la stessa
richiesta e «Puoi entrare dalle».
Eppure si è aggiunto un solo token.

Il testo che precede *dalle* è rimasto identico. Fortunatamente,
possiamo evitare di ripetere parte dei calcoli conservando alcuni
risultati intermedi in una memoria temporanea chiamata **KV cache**
(*key-value cache*). A ogni nuova previsione il Transformer riutilizza
questi risultati per ricalcolare i **pesi dell'attenzione**, che
indicano quanta importanza dare a ciascun token già letto.

Man mano che la risposta si allunga, però, la KV cache occupa sempre
più spazio. Per comprimerla proveremo a memorizzare i numeri che
contiene con una precisione ridotta. Applicheremo questa tecnica,
chiamata **quantizzazione**, anche ai parametri della rete. Quanta
memoria risparmieremo? E quanto cambieranno le risposte?

(parte-9)=
### IX · Architetture efficienti e contesti lunghi

Vedremo come modificare l'**architettura** di MiniLLM, cioè il modo
in cui sono organizzate e collegate le parti della rete. Possiamo
aumentare il numero di parametri senza usarli tutti a ogni previsione?

Proveremo una tecnica usata anche nei modelli linguistici di
DeepSeek, la **Mixture of Experts**. Sostituiremo una parte della
rete con otto reti più piccole, gli *esperti*. Per ogni token
MiniLLM imparerà a sceglierne due e a combinarne i risultati.

Chiamiamo **contesto** il testo che MiniLLM ha a disposizione per
prevedere il token successivo. Quando il contesto è molto lungo,
cercheremo di ridurre i calcoli dell'attenzione.

Per vedere se si perdono dettagli importanti, sposteremo l'orario
della biblioteca all'inizio, a metà e alla fine di un documento.
MiniLLM saprà ritrovarlo in tutti e tre i casi?

(parte-10)=
### X · Allineamento e apprendimento per rinforzo

Uno degli obiettivi dell'**allineamento** è insegnare a MiniLLM
a preferire le risposte che soddisfano meglio la richiesta ricevuta.
Vedremo come il modello può imparare dai giudizi che diamo alle
sue risposte.

Supponiamo di scrivere «La scorsa settimana ho studiato 12 ore,
questa settimana 15. Quando ho studiato di più e di quanto?».
Daremo più punti a «Questa settimana, con tre ore in più» che a
«Questa settimana», perché solo la prima risposta indica anche
la differenza.

Quel punteggio si chiama *ricompensa*. Usarlo per regolare i
parametri e rendere più probabili risposte complete è un esempio
di **apprendimento per rinforzo**.

(parte-11)=
### XI · Modelli di ragionamento

Un **modello di ragionamento** (*reasoning model*) è un modello
addestrato a risolvere problemi che richiedono più passaggi.
Vedremo come sviluppare questa capacità in MiniLLM e come
metterla alla prova.

Nella parte X abbiamo confrontato le ore di studio totali di due
settimane. Riprendiamo lo stesso esempio e cambiamo la domanda.

«La scorsa settimana ho studiato 12 ore in 3 giorni, questa
settimana 15 ore in 5 giorni. In quale settimana le giornate di
studio sono state, in media, più lunghe?»

Per rispondere servono più passaggi. Prima calcoliamo le due medie.
Per la scorsa settimana otteniamo 4 ore di studio al giorno (12 diviso 3),
per questa settimana 3 (15 diviso 5). Confrontando le due medie
possiamo rispondere «La scorsa settimana».

Verificheremo se MiniLLM riesce a risolvere il problema da solo,
senza usare la calcolatrice dell'assistente.

(parte-12)=
### XII · Gestione del contesto e RAG

Nella [parte IX](#parte-9) abbiamo visto come MiniLLM elabora un
contesto lungo. Ora vedremo come il nostro **assistente AI** lo
prepara. Dei messaggi presenti nella cronologia della chat, MiniLLM
può leggere solo quelli che l'assistente sceglie di inviargli.

Quando la chat si allunga, l'assistente può **comprimere il contesto**
riassumendo i messaggi più vecchi. Ma quali dettagli deve conservare?

Riprendiamo le due settimane di studio della parte XI. Se nel riassunto
restano le 12 ore della scorsa settimana e le 15 di questa, MiniLLM
può calcolare che questa settimana abbiamo studiato 3 ore in più.
Per confrontare le medie giornaliere, però, deve sapere anche in
quanti giorni abbiamo studiato ogni settimana.

Supponiamo ora di frequentare un corso e di aver già condiviso il
regolamento con l'assistente. Chiediamo «Questa settimana ho studiato
15 ore. Ho raggiunto il minimo richiesto?». L'assistente usa uno
strumento di ricerca per trovare nel regolamento il brano che fissa
il minimo a 16 ore settimanali. Poi invia quel brano a MiniLLM
insieme alla domanda. Il modello può così rispondere che manca un'ora
e citare la fonte.

Questo modo di combinare ricerca di informazioni e generazione della
risposta si chiama **RAG**, dall'inglese *Retrieval-Augmented Generation*.

(parte-13)=
### XIII · Agenti e uso degli strumenti

L'**assistente AI** è l'applicazione con cui dialoghiamo. Quando gli
affidiamo un compito e lasciamo che scelga di volta in volta come
portarlo a termine, l'assistente agisce da **agente AI**.

A guidare queste scelte è **MiniLLM**. Se il modello propone di usare
uno strumento, l'assistente verifica che l'azione sia consentita prima
di eseguirla. In base al risultato che riceve dall'assistente, MiniLLM
valuta se può già rispondere o se occorre un altro passo.

Per confrontare le due settimane di studio, questa volta alleghiamo
il foglio in cui annotiamo le ore. L'assistente usa il lettore
di file Excel e passa i dati a MiniLLM. Se manca la riga di mercoledì,
il modello può chiedere quante ore abbiamo studiato quel giorno.
Con i dati completi, può indicare quali somme affidare alla calcolatrice.

:::{figure} figure/l01-agente.svg
:alt: L'utente chiede in chat «A che ora apre la biblioteca sabato?». L'assistente AI inserisce la domanda nel contesto e lo invia a MiniLLM. Il modello propone una ricerca online. L'assistente verifica che la ricerca sia autorizzata e consulta il sito della biblioteca. Il sito indica «Sabato, apertura alle dieci». L'assistente aggiunge l'orario e la fonte al contesto e lo invia di nuovo a MiniLLM. Il modello genera la risposta «Secondo il sito, apre alle dieci» e la restituisce all'assistente, che la mostra in chat.

Nei tre avvisi della parte I mancava l'orario della biblioteca.
Stavolta l'assistente passa a MiniLLM la domanda e, dopo aver
consultato il sito, aggiunge al contesto l'orario e la fonte.
MiniLLM formula la risposta e l'assistente la mostra nella chat.
:::

(parte-14)=
### XIV · Programmazione su GPU e addestramento distribuito

Vedremo come ridurre il tempo che MiniLLM impiega a generare una
risposta. Riprendiamo il calcolo dei punteggi che la rete assegna
ai token del vocabolario. La **GPU**, il processore grafico, può
calcolarne molti contemporaneamente. Con PyTorch misureremo quanto
tempo richiede lo stesso calcolo sulla GPU e sulla **CPU**, il
processore centrale del computer.

La velocità dipende anche da dove conserviamo i **pesi della rete**,
parametri che MiniLLM impara durante l'addestramento. Mentre MiniLLM
genera una risposta, questi pesi restano fissi e il Transformer
ricalcola a ogni passo i [pesi dell'attenzione](#parte-8).

Se la scheda grafica ha abbastanza memoria, possiamo caricarvi
i pesi della rete una volta sola. Ogni volta che MiniLLM genera
un nuovo token, la GPU può così leggerli direttamente dalla propria
memoria, senza doverli trasferire nuovamente dalla memoria principale
del computer.

Alcuni esercizi facoltativi mostreranno come si programmano questi
calcoli. Scriveremo la stessa operazione in **C++** per la CPU e con
**CUDA** e **Triton** per la GPU.

Passeremo poi all'**addestramento distribuito**. Vedremo come più
dispositivi possono lavorare su gruppi diversi di esempi e combinare
i risultati per aggiornare i parametri dello stesso modello. Questi
passaggi si possono simulare anche con la sola CPU.

(parte-15)=
### XV · Servizi di inferenza e affidabilità

Riprenderemo il **server locale** che abbiamo sviluppato nella parte VII
per consentire ad altri programmi sul computer di utilizzare MiniLLM.

Anche il nostro assistente AI potrà servirsi del server. In questo caso,
l'assistente preparerà il contesto e lo invierà al server, che lo farà
elaborare a MiniLLM e restituirà all'assistente la risposta generata
dal modello.

Nella parte VIII abbiamo chiamato **inferenza** il lavoro che MiniLLM
svolge per generare una risposta. Quando il server mette questa
capacità a disposizione di altri programmi, diciamo che offre un
**servizio di inferenza**.

Nel progetto conclusivo vedremo come rendere affidabile questo
servizio anche quando più persone usano il nostro assistente AI
contemporaneamente.

Supponiamo che due persone inviino nello stesso momento i rispettivi
fogli con le ore di studio. Se una delle due annulla la propria
richiesta, il server continuerà a elaborare quella dell'altra?
Misureremo il tempo di risposta e ricostruiremo i calcoli per
verificare che l'assistente abbia usato solo il foglio associato
alla richiesta rimasta attiva.

## Come lavoreremo

In questo corso affiancheremo la teoria alla pratica. Ogni volta
che introdurremo un nuovo concetto, cercheremo di comprenderlo
attraverso esempi semplici, aiutandoci con illustrazioni e, quando
servirà, qualche calcolo su carta.

In quasi tutte le lezioni tradurremo quello che abbiamo imparato
in codice Python. Prima di eseguirlo, ci chiederemo quale risultato
ci aspettiamo e perché. Poi verificheremo se la nostra previsione
era corretta e proveremo a cambiare una cosa alla volta per capire
come influisce sul comportamento del modello.

Man mano che MiniLLM diventerà più complesso, impareremo anche a
misurarne i progressi, valutando la qualità delle risposte, la
velocità e la quantità di memoria necessaria per generarle.

## Quando servirà la matematica

La matematica ci aiuterà a capire come MiniLLM fa le sue previsioni
e come impara dai propri errori. Per seguire il tutorial bastano le
nozioni che si studiano nella scuola dell'obbligo, in particolare
l'aritmetica e le basi dell'algebra.

Spiegheremo da zero ogni nuovo concetto, con esempi semplici e
illustrazioni. Quando incontreremo una formula, vedremo che cosa
significa ogni simbolo e svolgeremo i calcoli passo dopo passo.

Nel sommario, la voce **Appendici → Matematica** raccoglie le
spiegazioni dei singoli argomenti. Non serve leggerle tutte in
anticipo. Quando una lezione richiede un nuovo concetto, fra i
prerequisiti si trova il collegamento alla sezione da leggere
prima di proseguire.

(prerequisiti-python)=
## Le basi di Python

Non occorre conoscere Python né aver mai scritto un programma.
Scriveremo insieme le prime righe di codice e vedremo come eseguirle
e dove leggere il risultato. Per capire come il programma lo ha
ottenuto, ne seguiremo l'esecuzione un'istruzione alla volta.

La voce **Appendici → Python** del sommario è dedicata a
un'introduzione illustrata al linguaggio. Come per la matematica,
i prerequisiti delle lezioni rimandano alle sezioni da leggere
di volta in volta. Per chi conosce già il C++, l'introduzione
propone anche alcuni confronti fra i due linguaggi.

## Da dove cominciare

Il primo modulo è dedicato al linguaggio dell'intelligenza artificiale.
Che differenza c'è, per esempio, tra *apprendimento automatico* e
*apprendimento profondo*? Per capirlo riprenderemo il suggeritore
di parole della tastiera.

:::{note} I libri che ci accompagneranno
:class: dropdown

Per capire come si costruisce un modello linguistico prenderemo spunto
da [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch)
di Sebastian Raschka. Più avanti ci aiuteranno anche
[il libro di Vizuara su DeepSeek](https://www.manning.com/books/build-a-deepseek-model-from-scratch)
e [quello di Raschka sul ragionamento](https://www.manning.com/books/build-a-reasoning-model-from-scratch).

Per le reti neurali ci aiuteranno anche le illustrazioni di
[Understanding Deep Learning](https://udlbook.github.io/udlbook/) di
Simon Prince. Per capire come rappresentare il linguaggio, consulteremo
[Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/)
di Daniel Jurafsky e James H. Martin.

Sceglieremo da queste letture le spiegazioni più utili al passo che
stiamo affrontando. Si può seguire tutto il percorso anche senza
avere i libri a disposizione.
:::
