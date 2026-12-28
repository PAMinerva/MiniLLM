# B · Basi numeriche e byte

Il valore `195` della prima parte di `é` si può scrivere anche `11000011`
in binario o `C3` in esadecimale. Come si riconosce che queste tre scritture
indicano lo stesso numero? Per scoprirlo basta partire da due interruttori.

(b-scelte)=
## B.1 · Una scelta per ogni posizione

Un **bit** è un'informazione che può valere `0` oppure `1`. Scriviamo
i due valori e aggiungiamo a destra di ciascuno un secondo bit, prima
`0` e poi `1`. Manteniamo anche gli zeri iniziali, così da vedere tutte
le posizioni.

:::{figure} figure/appendice-b/albero.svg
:alt: Da una sequenza vuota si passa a 0 e 1. Ogni ramo si divide di nuovo e otteniamo 00, 01, 10 e 11.

Ogni posizione aggiunta raddoppia il numero di sequenze. Con due bit si arriva a quattro possibilità.
:::

Una **potenza** è una scrittura compatta per una moltiplicazione ripetuta.
In $2^3$ la *base* è 2 e l'*esponente* è 3. Moltiplichiamo tre fattori
uguali a due, ottenendo $2\times2\times2=8$. La convenzione $2^0=1$
corrisponde qui all'unica sequenza di lunghezza zero, quella vuota.

Nel laboratorio un **byte** ha otto bit. Perciò il numero di sequenze è

$$
2^8=2\times2\times2\times2\times2\times2\times2\times2=256.
$$ (eq-b-combinazioni-otto-bit)

(b-byte)=
## B.2 · Perché l'ultimo valore è 255?

Assegniamo il primo posto allo zero. Con un bit possiamo quindi
rappresentare gli interi senza segno 0 e 1, con due bit gli interi
da 0 a 3. Un numero **senza segno** può essere zero o positivo.

:::{figure} figure/appendice-b/intervallo.svg
:alt: Una fila di quattro posizioni numerate da 0 a 3 e una fila di 256 posizioni numerate da 0 a 255.

Il numero di posti e il numero scritto sull'ultimo posto differiscono di uno quando si parte da zero.
:::

Per otto bit il massimo è $2^8-1=255$. Il valore `256` richiede una
posizione in più. Questo spiega sia la lunghezza del vocabolario sia il
controllo degli identificatori in `ByteTokenizer::decode`.

[Ritorno alla scelta del vocabolario nel passo 1.1](#byte-vocabolario).

(b-pesi)=
## B.3 · Leggere un numero in base due

Nella scrittura decimale il valore di una cifra dipende dalla posizione.
Per esempio $195=1\times100+9\times10+5\times1$. Spostandosi di una
posizione verso sinistra, il valore della posizione si moltiplica per dieci.

In **base due**, detta anche *binaria*, le cifre disponibili sono `0` e `1`.
La posizione più a destra vale uno. Ogni spostamento verso sinistra
raddoppia il valore. Sommiamo soltanto i valori dove la cifra è `1`.

:::{figure} figure/appendice-b/pesi.svg
:alt: Le cifre di 11000011 selezionano 128, 64, 2 e 1. La somma è 195.

La figura si legge per colonne. Una cifra zero esclude il valore della posizione dalla somma.
:::

Il pedice indica la base in cui stiamo leggendo le cifre.

$$
(11000011)_2=128+64+2+1=(195)_{10}.
$$ (eq-b-da-binario-a-decimale)

Per un controllo veloce, accendiamo solo la posizione da 64 e quella da 1.
Otteniamo `01000001`, cioè il byte 65 della lettera `A`.

(b-hex)=
## B.4 · Da quattro bit a una cifra esadecimale

Quattro bit danno $2^4=16$ combinazioni. Possiamo assegnare un simbolo a
ciascuna, usando le dieci cifre abituali e le lettere `A`, `B`, `C`, `D`, `E`,
`F` per i valori da 10 a 15. Questa è la **base sedici**, detta *esadecimale*.

:::{figure} figure/appendice-b/hex.svg
:alt: Dividiamo 11000011 in 1100, che vale 12 e si scrive C, e 0011, che vale 3. Il byte è C3.

Ogni metà del byte occupa una cifra esadecimale. Anche lo zero iniziale di un gruppo ha il suo posto.
:::

La lettera `C` a sinistra vale dodici gruppi da sedici. Perciò
$(\mathrm{C3})_{16}=12\times16+3=195$. In C++ lo stesso valore si può
scrivere `0xC3`. Per il secondo byte, `0xA9`, otteniamo $10\times16+9=169$.

### B.4.1 · Il caso di é

La scrittura `U+00E9` identifica il numero Unicode della lettera composta
`é`. Il prefisso `U+` indica che seguono cifre esadecimali. Il suo valore è
$14\times16+9=233$. UTF-8 è la regola che traduce quel numero in byte.

:::{figure} figure/appendice-b/codifica.svg
:alt: Il punto di codice U+00E9 vale 233. UTF-8 lo codifica nei due byte C3 e A9. Ciascun byte ha due scritture, 195 e 169 in decimale.

Cambiare base riscrive lo stesso valore. Applicare UTF-8 produce la sequenza di byte che rappresenta il carattere.
:::

**Verifica autonoma.** Come si scrive `10101001` in decimale e in
esadecimale? Perché leggere direttamente `233` come l'unico byte di
`é` darebbe un risultato sbagliato?

:::{tip} Soluzione
:class: dropdown
Sommiamo $128+32+8+1=169$. Le due metà sono `1010` e `1001`, quindi `A9`.
Il 233 identifica il punto di codice. La sua rappresentazione UTF-8 completa è
`C3 A9`, cioè due byte. `A9` è il secondo.
:::

[Ritorno all'esempio UTF-8 del passo 1.1](#esempio-utf8).
