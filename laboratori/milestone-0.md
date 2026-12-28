# 0 · Come impara MiniLLM?

## Passo 0.1 — La lettera successiva

Per studiare il suggeritore con carta e penna, cominciamo dalle lettere.
Sul foglio scriviamo un messaggio di esempio, `abacaba`, e sotto
l'inizio di un nuovo messaggio, `aba`. Se possiamo suggerire una sola
lettera per continuarlo, **quale scegliamo?** Annotiamo anche gli
indizi su cui si basa la previsione.

:::{note} Prerequisiti
Per cominciare basta contare. Per un ripasso delle frequenze si può
partire da [A.1 · Dalle osservazioni ai conteggi](#a-conteggi).
La parte C++ usa un ciclo, due contatori e una funzione.
:::

:::{figure} figure/milestone-0/nastro.svg
:alt: Sopra, il testo completo abacaba. Sotto, un nuovo inizio aba con la quarta casella vuota.

Il testo sopra è l'esempio da studiare. Sul secondo nastro dobbiamo decidere che cosa scrivere.
:::

### 0.1.1 Stabilire che cosa può vedere il programma

Un **modello** è una regola che usa informazioni disponibili per produrre
una previsione. Un **modello linguistico** stima quali continuazioni di un
testo siano plausibili. Per capire una decisione dall'inizio alla fine,
oggi limitiamo MiniLLM a un unico caso.

- Il testo di esempio contiene soltanto `a`, `b` e `c`.
- Il programma guarda **solo l'ultima lettera** del nuovo messaggio.
- Studiamo il caso in cui quella lettera è `a` e le continuazioni osservate
  sono `b` o `c`.

La parte del testo che il programma può usare si chiama **contesto**.
Una coppia di unità consecutive si chiama **bigramma**. Per ora ciascuna
unità è una lettera. MiniLLM userà una sola riga di una tabella di bigrammi,
quella dedicata ad `a`.

### 0.1.2 Imparare dal testo

Le lettere del testo che abbiamo scelto sono i **dati di addestramento**.
L'**addestramento** (*training*) è il procedimento che ricava dai dati i
valori da conservare. In questa versione conserveremo due conteggi.

Facciamo scorrere una finestra di due lettere, una posizione per volta.
La prima lettera è ciò che conosciamo, la seconda è la risposta che abbiamo
osservato. Segniamo tutte le finestre che cominciano con `a`.

:::{figure} figure/milestone-0/coppie.svg
:alt: Le sei coppie sono ab, ba, ac, ca, ab e ba. La prima, la terza e la quinta cominciano per a.

L'ultima `a` non apre alcuna coppia. Dopo di lei non c'è una lettera da osservare.
:::

Per ogni `ab` aggiungiamo una tacca nella colonna di `b` e per ogni
`ac` una nella colonna di `c`. Una volta letto tutto il testo, possiamo
mettere da parte il foglio originale. Per decidere basta la riga della tabella.

:::{figure} figure/milestone-0/addestramento.svg
:alt: I contatori di b e c partono da zero, poi diventano 1 e 0, 1 e 1, infine 2 e 1.

Ogni colonna mostra i valori dopo aver letto la coppia indicata. Le altre coppie lasciano invariata questa riga.
:::

I numeri che descrivono ciò che il modello ha appreso si chiamano
**parametri**. Qui utilizziamo i conteggi per ricavare le probabilità
delle due continuazioni. In seguito vedremo come imparare parametri
anche quando non basta contare.

(inferenza-a)=
### 0.1.3 Fare una previsione

Il passaggio dai conteggi alle probabilità è spiegato in
[A.2 · Quali casi contano?](#a-condizione) e
[A.3 · Leggere le probabilità](#a-probabilita). Dopo la lettura si può
riprendere da qui.

L'**inferenza** consiste nell'usare ciò che MiniLLM ha imparato per
rispondere a una richiesta. Riceviamo `aba`. La lettera finale è `a`,
quindi leggiamo la riga che abbiamo appena costruito, lasciandola intatta.

:::{figure} figure/milestone-0/inferenza.svg
:alt: Sia aba sia aca terminano in a. MiniLLM consulta la stessa riga e trova due casi per b e uno per c.

MiniLLM dà la stessa previsione a due inizi diversi. Nella sua finestra entra una sola lettera.
:::

La lettera `b` è comparsa due volte su tre. La lettera `c` una volta su tre.
Queste stime sono la **previsione**. Per **generare** il prossimo carattere
ci serve anche un criterio di scelta. Oggi scegliamo il più frequente e,
in caso di parità, lasciamo la risposta in sospeso. Dopo `aba` scriviamo `b`.

Anche `c` può sembrare una buona scelta. Il testo `abacaba`, infatti,
comincia proprio con `abac`. Per accorgercene abbiamo usato una parte
del messaggio che MiniLLM ignora. Quanto cambierebbe la previsione se
anche il modello potesse usare più di una lettera?

### 0.1.4 Seguire l'esecuzione in C++

Questo piccolo esperimento è completo e indipendente. Salviamo il codice in
`/tmp/minillm-01.cpp`. Il modello lavora sul caso specifico appena studiato.
Il passo 1.1 preparerà il componente riutilizzabile per testi più generali.

```cpp
#include <iostream>
#include <string_view>

struct Conteggi {
    int b = 0;
    int c = 0;
};

Conteggi addestra(std::string_view testo) {
    Conteggi riga;
    for (std::size_t i = 1; i < testo.size(); ++i) {
        if (testo[i - 1] != 'a') continue;
        if (testo[i] == 'b') ++riga.b;
        if (testo[i] == 'c') ++riga.c;
    }
    return riga;
}

char suggerisci(const Conteggi& riga, std::string_view inizio) {
    if (inizio.empty() || inizio.back() != 'a') return '?';
    if (riga.b == riga.c) return '?';
    return riga.b > riga.c ? 'b' : 'c';
}

int main() {
    const auto riga = addestra("abacaba");
    std::cout << riga.b << ' ' << riga.c << '\n';
    std::cout << suggerisci(riga, "aba") << '\n';
    std::cout << suggerisci(riga, "aca") << '\n';
}
```

Il ciclo parte da `i = 1` perché `i` indica la **seconda** lettera della
coppia. Il controllo `testo[i - 1]` decide se la coppia appartiene alla riga.
Quando usciamo dal ciclo, il programma restituisce i conteggi.

`suggerisci` riceve la riga per riferimento costante. Può leggerla senza
modificarla. Il segno `?` indica che ci asteniamo, per esempio se il testo è
vuoto, manca la riga o i conteggi sono pari. Per scegliere la lettera più
frequente basta confrontare direttamente i due conteggi.

```bash
clang++ -std=c++20 -Wall -Wextra /tmp/minillm-01.cpp -o /tmp/minillm-01
/tmp/minillm-01
```

Prima di guardare l'output, seguiamo il ciclo per `i = 3`.
Quale contatore cambia?

:::{tip} Verifica
:class: dropdown
A quella iterazione la coppia è `ac` e il contatore di `c` passa da zero a uno.
Il programma completo stampa

```text
2 1
b
b
```
:::

(cambia-dati)=
### 0.1.5 Cambiare solo i dati

Sostituiamo `abacaba` con `acabaca`, lasciando identiche le due richieste.
Quali saranno le tre righe di output? Prima annotiamo la previsione,
poi ricompiliamo ed eseguiamo il programma.

:::{figure} figure/milestone-0/confronto.svg
:alt: Con abacaba vince b con due osservazioni. Con acabaca vince c con due osservazioni. La richiesta è sempre aba.

Il programma esegue le stesse istruzioni. Il testo su cui si addestra determina la risposta.
:::

Abbiamo appena osservato un esempio di **apprendimento automatico**
(*machine learning*). Abbiamo scritto la regola per imparare dai dati
e la regola per scegliere. Il risultato dipende dagli esempi forniti.
Questo è uno dei modi in cui si realizzano sistemi di intelligenza artificiale.

Proviamo anche `abaca` e poi `a`. In entrambi i casi il programma risponde `?`.
Che cosa cambia nei conteggi? [A.4 · Parità e dati mancanti](#a-parita)
permette di controllare la risposta.

### 0.1.6 Prima di proseguire

- [ ] Come si ricostruiscono a mano i due contatori su un testo diverso?
- [ ] Quale istruzione cambia ciò che il modello ha imparato?
- [ ] Perché chiedere dieci volte una previsione lascia invariata la riga?
- [ ] Che differenza c'è fra la probabilità assegnata a `c` e la lettera scelta per la stampa?

Conserviamo i due casi `abacaba` e `acabaca`. Li riuseremo per controllare
che MiniLLM si comporti ancora allo stesso modo quando leggerà numeri
al posto delle lettere.

Nel primo programma una lettera occupava sempre una posizione della
stringa. Che cosa succede se al posto di `a` scriviamo `é`? Lo vedremo
nel passo **[1.1 · Dal testo ai token](milestone-1.md)**.
