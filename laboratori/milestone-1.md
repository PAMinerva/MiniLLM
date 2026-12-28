# 1 · Dal testo ai token

Nel [primo esperimento](milestone-0.md) MiniLLM leggeva una lettera alla
volta. Per `abacaba` bastava scorrere una stringa C++ posizione per posizione.
Sostituiamo la prima `a` con `é`. Sullo schermo la lunghezza sembra
la stessa. Il programma visiterà ancora sette posizioni?

## Passo 1.1 — Byte, caratteri, token e ID

:::{note} Prerequisiti
Serve saper leggere un ciclo C++ e lavorare con una stringa. Per un
ripasso della scrittura binaria si può partire da
[B.1 · Una scelta per ogni posizione](#b-scelte).
Per compilare gli esempi useremo C++20, Clang e CMake. Questo passo si
può eseguire interamente sulla CPU.
:::

### 1.1.1 Obiettivo concreto

MiniLLM ha bisogno di rappresentare qualsiasi testo con numeri interi.
Il componente che divide il testo in unità, dette **token**, e associa
loro degli identificatori numerici (**ID**) si chiama **tokenizer**.
Costruiremo la versione più semplice, `ByteTokenizer`.

`encode` trasforma il testo in una sequenza di ID. `decode` usa questi ID
per ricostruire il testo. Fare andata e ritorno si chiama **round trip**.

:::{figure} figure/milestone-1/ciclo.svg
:alt: La lettera é diventa gli ID 195 e 169 con encode. Con decode si ritrova la stessa lettera.

Il test confronta ciò che è entrato con ciò che è uscito, byte per byte.
:::

In C++ il contratto da verificare è `decode(encode(testo)) == testo`.
Un **byte** è una piccola unità di memoria. Nella prima versione ogni
byte corrisponderà a un token e il suo valore sarà l'ID.

### 1.1.2 Prima previsione

Il demo di MiniLLM userà una frase con accenti, spazi, ideogrammi e un'emoji.

```text
naïve café 你好 🙂
```

Prima di eseguire il programma, annotiamo nel diario le risposte a
tre domande.

1. `encode` riuscirà a rappresentare tutti i simboli?
2. `decode` ricostruirà esattamente la stringa?
3. Il numero di token sarà uguale al numero di lettere visibili?

Per controllare la previsione, seguiamo il percorso di ogni simbolo
dal testo alla memoria, poi dalla memoria agli ID.

(byte-vocabolario)=
### 1.1.3 Dal bit al byte

Nel nostro ambiente un byte contiene otto **bit**, ciascuno dei quali
può valere zero oppure uno. Interpretato come intero senza segno, il byte
può assumere i valori da 0 a 255. Il calcolo che porta a questo intervallo
è spiegato in [B.2 · Perché l'ultimo valore è 255?](#b-byte).

Il **vocabolario** è l'insieme dei token che il tokenizer conosce.
Riserviamo un posto a ognuno dei 256 valori possibili. Tra questi ci
sono anche i tre che ci servono per rappresentare `abacaba`.

:::{figure} figure/milestone-1/riga.svg
:alt: Il testo abacaba viene codificato negli identificatori 97, 98, 97, 99, 97, 98 e 97.

Nel primo esperimento le coppie `ab` e `ac` diventano rispettivamente `97, 98` e `97, 99`. Le posizioni delle coppie sono rimaste le stesse.
:::

### 1.1.4 Caratteri e Unicode

Un **carattere** è un elemento astratto di un sistema di scrittura.
Unicode è lo standard che assegna ai caratteri numeri chiamati
**punti di codice** (*code point*). Un solo simbolo sullo schermo
può anche corrispondere a più punti di codice, come vedremo al passo 1.1.8.

Dopo il prefisso `U+` scriviamo il numero in esadecimale.
[B.4 · Da quattro bit a una cifra esadecimale](#b-hex) spiega come leggere
le lettere che compaiono fra le cifre della tabella.

| Simbolo | Nome semplificato | Code point |
|---|---|---|
| `A` | lettera A maiuscola | `U+0041` |
| `é` | e con accento acuto | `U+00E9` |
| `你` | carattere CJK | `U+4F60` |
| `🙂` | faccina leggermente sorridente | `U+1F642` |

Il punto di codice identifica il carattere. Per salvarlo in un file
occorre decidere come rappresentarlo.

(esempio-utf8)=
### 1.1.5 Dai punti di codice ai byte UTF-8

Una **codifica del testo** stabilisce come trasformare i punti di codice
in byte. Useremo **UTF-8**, che impiega da uno a quattro byte per punto di
codice. I caratteri dell'insieme **ASCII**, fra cui le lettere inglesi senza
accenti, le cifre da 0 a 9 e lo spazio, occupano un byte ciascuno.

| Testo | Byte UTF-8 in decimale | Numero di byte |
|---|---|---:|
| `A` | `[65]` | 1 |
| `é` | `[195, 169]` | 2 |
| `你` | `[228, 189, 160]` | 3 |
| `🙂` | `[240, 159, 153, 130]` | 4 |

:::{figure} figure/milestone-1/lunghezze.svg
:alt: A occupa il byte 65, é i byte 195 e 169, la faccina i byte 240, 159, 153 e 130. In tutto sono sette.

Tre simboli, sette posizioni nella stringa. Leggendo la figura dall'alto verso il basso si vedono i confini di ogni gruppo.
:::

Il terminale interpreta i sette byte di `Aé🙂` come tre simboli.
`std::string::size()` conta invece le sette posizioni in memoria.
Ora possiamo rispondere alla domanda iniziale. `ébacaba` occupa otto byte,
uno più di `abacaba`.

### 1.1.6 Byte, token, vocabolario e token ID

Abbiamo scelto di usare un byte per token. Altri tokenizer possono scegliere
una parte di una parola, una parola frequente o più segni di punteggiatura.
Un ID identifica una voce all'interno di un vocabolario. Se cambiamo
vocabolario, lo stesso numero potrebbe indicare una sequenza diversa.

Per la stringa `Aé🙂` MiniLLM riceve gli ID seguenti.

```text
[65, 195, 169, 240, 159, 153, 130]
```

Il primo ID, `65`, rappresenta tutta la lettera `A`. Il secondo, `195`,
rappresenta soltanto il primo byte di `é`. È per questo che dovremo poter
usare più token consecutivi per capire il contesto.

### 1.1.7 Perché partire dai byte

Esistono esattamente 256 valori possibili per un byte. Se il vocabolario li
contiene tutti, possiamo rappresentare qualunque sequenza di byte e quindi
qualunque testo UTF-8 senza incontrare un carattere sconosciuto.

Otteniamo così **copertura completa**, anche per simboli mai incontrati,
e **reversibilità**, perché conserviamo i byte nello stesso ordine.
Non dobbiamo introdurre un token speciale per i caratteri sconosciuti.

Lo svantaggio è la lunghezza. Una frase può richiedere molti token.
Nel passo 1.2 studieremo **Byte Pair Encoding** (BPE), un algoritmo che
raggruppa sequenze frequenti di byte in token più grandi.

### 1.1.8 Nessuna normalizzazione implicita

La lettera `é` può arrivare come un unico punto di codice oppure come
una `e` seguita da un accento combinante, cioè un segno che si sovrappone
alla lettera precedente.

:::{figure} figure/milestone-1/normalizzazione.svg
:alt: La é composta, U+00E9, richiede i byte 195 e 169. La e e l'accento U+0301 separati richiedono 101, 204 e 129.

Le due scritture possono apparire identiche. Il confronto dei byte rivela quale abbiamo ricevuto.
:::

La **normalizzazione Unicode** è una trasformazione che può portare le due
scritture alla stessa forma. Il nostro tokenizer conserva la forma iniziale
per poter restituire esattamente i byte in ingresso.

### 1.1.9 Struttura del laboratorio C++

Nella cartella `minillm-cpp/` si trovano i cinque file che useremo.

```text
minillm-cpp/
├── CMakeLists.txt
├── include/minillm/byte_tokenizer.hpp
├── src/byte_tokenizer.cpp
├── examples/byte_tokenizer_demo.cpp
└── tests/byte_tokenizer_tests.cpp
```

L'header dichiara le due operazioni pubbliche. Il sorgente `.cpp` le
implementa. Il demo ne mostra l'output, i test lo controllano e
`CMakeLists.txt` specifica come compilare e collegare i componenti.

### 1.1.10 Il contratto di `ByteTokenizer`

In `include/minillm/byte_tokenizer.hpp` partiamo dai due metodi pubblici.

```cpp
#pragma once

#include <cstdint>
#include <string>
#include <string_view>
#include <vector>

namespace minillm {

using TokenId = std::uint32_t;

class ByteTokenizer {
public:
    [[nodiscard]] std::vector<TokenId> encode(std::string_view text) const;

    [[nodiscard]] std::string decode(
        const std::vector<TokenId>& token_ids
    ) const;
};

} // namespace minillm
```

Seguiamo il percorso degli argomenti e dei risultati.

- `TokenId` è un nome più espressivo per `std::uint32_t`, un intero senza segno
  di 32 bit. In questa versione useremo soltanto `0..255`, ma gli ID più grandi
  serviranno ai futuri raggruppamenti BPE e token speciali.
- `std::string_view` permette a `encode` di osservare i byte di una stringa
  senza copiarli prima.
- `std::vector<TokenId>` è una sequenza dinamica di token ID.
- `const` dopo il nome del metodo dichiara che l'operazione non modifica lo
  stato del tokenizer.
- `[[nodiscard]]` chiede al compilatore di avvisare se ignoriamo per errore il
  valore restituito.
- `const std::vector<TokenId>&` passa il vettore a `decode` senza copiarlo e
  impedisce alla funzione di modificarlo.

Il `ByteTokenizer` è una classe senza stato. Ogni chiamata dipende solo
dal suo input. Manteniamo comunque l'astrazione perché nei passi successivi il
tokenizer dovrà conservare raggruppamenti e token speciali.

### 1.1.11 Implementare `encode`

In `src/byte_tokenizer.cpp` troviamo il ciclo che produce gli ID.

```cpp
std::vector<TokenId> ByteTokenizer::encode(std::string_view text) const {
    std::vector<TokenId> token_ids;
    token_ids.reserve(text.size());

    for (const char raw_byte : text) {
        const auto byte = static_cast<unsigned char>(raw_byte);
        token_ids.push_back(static_cast<TokenId>(byte));
    }

    return token_ids;
}
```

Come cambia il contenuto del vettore durante l'esecuzione?

1. `token_ids` nasce vuoto.
2. `reserve(text.size())` prepara lo spazio per un ID per byte. La dimensione
   logica resta zero e il ciclo evita riallocazioni inutili.
3. Il ciclo `for` visita ogni `char` contenuto nella `std::string`. Qui il
   `char` è trattato come contenitore di un byte, non come carattere Unicode.
4. Convertiamo il valore a `unsigned char`.
5. Inseriamo il valore `0..255` nel vettore degli ID.
6. Restituiamo il vettore completo.

La conversione a `unsigned char` è essenziale. Lo standard C++ permette a
`char` di essere signed oppure unsigned a seconda della piattaforma. Se fosse
signed, un byte come 195 potrebbe apparire come un numero negativo. La
conversione lo riporta esplicitamente nel range desiderato `0..255`.

:::{figure} figure/milestone-1/encode.svg
:alt: Per é il vettore inizialmente vuoto contiene 195 dopo la prima iterazione e 195, 169 dopo la seconda.

`reserve` prepara lo spazio. È `push_back` ad aggiungere un elemento a ogni passaggio.
:::

Il ciclo può copiare i due byte di `é` senza sapere a quale carattere
appartengano. Per riconoscere `195` nei bit mostrati dal debugger
si può consultare [B.3 · Leggere un numero in base due](#b-pesi).

### 1.1.12 Implementare `decode`

Nello stesso file, `decode` legge gli ID e ricostruisce la stringa.

```cpp
std::string ByteTokenizer::decode(
    const std::vector<TokenId>& token_ids
) const {
    std::string text;
    text.reserve(token_ids.size());

    for (const TokenId token_id : token_ids) {
        if (token_id > 255) {
            throw std::out_of_range(
                "ByteTokenizer::decode accetta soltanto token ID tra 0 e 255"
            );
        }

        const auto byte = static_cast<unsigned char>(token_id);
        text.push_back(static_cast<char>(byte));
    }

    return text;
}
```

Seguiamo il percorso inverso, facendo attenzione all'ordine dei controlli.

1. Creiamo una `std::string` vuota per raccogliere i byte.
2. Visitiamo ciascun ID.
3. Rifiutiamo gli ID maggiori di 255 perché superano il valore massimo
   ammesso dalla nostra tabella.
4. Convertiamo l'ID nel byte corrispondente.
5. Aggiungiamo il byte alla stringa conservando l'ordine.

Quando tutti i byte UTF-8 sono di nuovo contigui, il terminale può interpretarli
come testo e mostrare nuovamente `é`, `你` o `🙂`.

:::{figure} figure/milestone-1/decode.svg
:alt: La sequenza 65, 256, 66 arriva al controllo di decode. 65 viene copiato, 256 genera un'eccezione e 66 non viene letto.

Il controllo avviene prima della conversione in byte. L'eccezione interrompe il ciclo e il chiamante non riceve un testo parziale.
:::

Senza il controllo, il valore 256 convertito in un byte senza segno
diventerebbe 0 sul nostro sistema. Sarebbe un errore silenzioso.

### 1.1.13 Rendere visibile il risultato

Il demo in `examples/byte_tokenizer_demo.cpp` riprende la frase del passo 1.1.2.

```cpp
#include "minillm/byte_tokenizer.hpp"

#include <iostream>
#include <string>

int main() {
    const std::string input = "naïve café 你好 🙂";
    const minillm::ByteTokenizer tokenizer;

    const auto token_ids = tokenizer.encode(input);
    const auto output = tokenizer.decode(token_ids);

    std::cout << "Testo originale: " << input << '\n';
    std::cout << "Numero di byte: " << input.size() << '\n';
    std::cout << "Token ID: [";

    for (std::size_t i = 0; i < token_ids.size(); ++i) {
        if (i != 0) {
            std::cout << ", ";
        }
        std::cout << token_ids[i];
    }

    std::cout << "]\n";
    std::cout << "Testo ricostruito: " << output << '\n';
    std::cout << "Round trip byte-per-byte: "
              << (output == input ? "OK" : "ERRORE") << '\n';
}
```

Il confronto `output == input` controlla la lunghezza e il contenuto delle
due stringhe. Prima di leggere l'output atteso, riprendiamo la previsione
annotata nel diario.

```text
Testo originale: naïve café 你好 🙂
Numero di byte: 24
Token ID: [110, 97, 195, 175, 118, 101, 32, 99, 97, 102,
           195, 169, 32, 228, 189, 160, 229, 165, 189, 32,
           240, 159, 153, 130]
Testo ricostruito: naïve café 你好 🙂
Round trip byte-per-byte: OK
```

:::{figure} figure/milestone-1/demo.svg
:alt: naïve usa 6 byte, café 5, i due caratteri cinesi 6 e l'emoji 4. I tre spazi aggiungono un byte ciascuno, per un totale di 24.

Ogni casella rappresenta una posizione nella stringa. Anche gli spazi entrano nel conteggio.
:::

Il numero 24 conta i byte e, in questo tokenizer, anche i token. Se il
totale previsto era diverso, cerchiamo il primo gruppo in cui il nostro
conteggio si discosta da quello della figura.

### 1.1.14 Costruire test che provino davvero il contratto

Un singolo esempio stampato non basta. Il file
`tests/byte_tokenizer_tests.cpp` contiene tre categorie di test.

#### 1.1.14.1 Byte UTF-8 attesi

Partiamo da `Aé🙂`, di cui conosciamo tutti e sette i byte.

```cpp
void test_expected_utf8_bytes() {
    const minillm::ByteTokenizer tokenizer;
    const auto actual = tokenizer.encode("Aé🙂");
    const std::vector<minillm::TokenId> expected = {
        65,                    // A: un byte ASCII
        195, 169,              // é: due byte UTF-8
        240, 159, 153, 130,    // 🙂: quattro byte UTF-8
    };

    require(actual == expected,
            "Gli ID non corrispondono ai byte UTF-8 attesi");
}
```

Questo controllo può scoprire perfino due errori che si compensano. Per
esempio, se `encode` e `decode` scambiassero entrambi i byte di `é`,
il testo finale sarebbe corretto ma gli ID intermedi sarebbero sbagliati.

#### 1.1.14.2 Round trip su categorie diverse

La funzione di supporto controlla sia l'output sia il numero di ID.

```cpp
void require_round_trip(
    const minillm::ByteTokenizer& tokenizer,
    const std::string& input
) {
    const auto token_ids = tokenizer.encode(input);
    const auto output = tokenizer.decode(token_ids);

    require(output == input,
            "Il round trip non ha conservato tutti i byte");
    require(token_ids.size() == input.size(),
            "Un byte tokenizer deve produrre un token per byte");
}
```

Applichiamola a cinque testi con alfabeti diversi.

```cpp
require_round_trip(tokenizer, "plain ASCII");
require_round_trip(tokenizer, "naïve café");
require_round_trip(tokenizer, "你好");
require_round_trip(tokenizer, "🙂");
require_round_trip(tokenizer, "naïve café 你好 🙂");
```

Questi casi coprono sequenze UTF-8 da uno, due, tre e quattro byte per code
point.

Per l'ultimo caso inseriamo un byte zero tra due lettere.

```cpp
require_round_trip(tokenizer, std::string{"A\0B", 3});
```

Il `\0` è il byte zero. Alcune API C tradizionali lo interpretano come fine
di una stringa. La costruzione con lunghezza esplicita conserva anche ciò
che segue il byte zero.

:::{figure} figure/milestone-1/zero.svg
:alt: Il costruttore che si ferma al primo zero legge solo A. Passando la lunghezza 3 si conservano A, zero e B.

Per testare il tokenizer passiamo una stringa di lunghezza tre. Il vettore atteso contiene `65, 0, 66`.
:::

#### 1.1.14.3 Input non valido per `decode`

L'ultimo test passa a `decode` un ID appena oltre il limite consentito.

```cpp
bool exception_seen = false;

try {
    static_cast<void>(tokenizer.decode({256}));
} catch (const std::out_of_range&) {
    exception_seen = true;
}

require(exception_seen,
        "decode deve rifiutare gli ID maggiori di 255");
```

Questo non significa che l'intero progetto non userà mai ID maggiori di 255.
Significa soltanto che il **ByteTokenizer attuale** non sa ancora decodificarli.
Nel tokenizer BPE gli ID aggiuntivi avranno una tabella di decodifica esplicita.

### 1.1.15 Configurare la build

Vediamo come `CMakeLists.txt` definisce la libreria, il demo e il programma di test.

```cmake
cmake_minimum_required(VERSION 3.16)

project(minillm_cpp LANGUAGES CXX)

add_library(byte_tokenizer
    src/byte_tokenizer.cpp
)

target_include_directories(byte_tokenizer
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/include
)

target_compile_features(byte_tokenizer PUBLIC cxx_std_20)

add_executable(byte_tokenizer_demo
    examples/byte_tokenizer_demo.cpp
)
target_link_libraries(byte_tokenizer_demo PRIVATE byte_tokenizer)

enable_testing()

add_executable(byte_tokenizer_tests
    tests/byte_tokenizer_tests.cpp
)
target_link_libraries(byte_tokenizer_tests PRIVATE byte_tokenizer)

add_test(
    NAME byte_tokenizer_tests
    COMMAND byte_tokenizer_tests
)
```

Nel file si distinguono tre gruppi di istruzioni.

- `add_library` compila il componente riutilizzabile. `target_include_directories`
  ne espone l'header e `cxx_std_20` richiede lo standard C++20.
- `add_executable` crea il demo e il programma di test. `target_link_libraries`
  collega entrambi alla stessa implementazione.
- `enable_testing` abilita i test e `add_test` registra il programma presso CTest.

### 1.1.16 Compilare ed eseguire

Dalla cartella principale `LLM-Study/` configuriamo la build e compiliamo.

```bash
cmake -S minillm-cpp -B /tmp/minillm-cpp-build-clang \
  -DCMAKE_CXX_COMPILER=/usr/bin/clang++
cmake --build /tmp/minillm-cpp-build-clang
```

`-S` indica la directory dei sorgenti. `-B` indica la directory della build. La
build viene messa in `/tmp` per non mescolare file generati e sorgenti.
L'opzione `CMAKE_CXX_COMPILER` seleziona esplicitamente Clang. Il nome
distinto `minillm-cpp-build-clang` evita di riutilizzare una cache CMake creata
in precedenza con GCC.

Prima di eseguire il demo, proviamo a prevedere il numero di token,
i byte finali dell'emoji e l'esito del round trip.

```bash
/tmp/minillm-cpp-build-clang/byte_tokenizer_demo
```

Confrontiamo l'output con la previsione e avviamo i test.

```bash
ctest --test-dir /tmp/minillm-cpp-build-clang --output-on-failure
```

Se il test passa, CTest riepiloga il risultato.

```text
100% tests passed, 0 tests failed out of 1
```

Se un test fallisce, prima di proseguire occorre capirne il motivo.
Stampiamo input, ID e output e cerchiamo la prima posizione in cui i
byte differiscono.

### 1.1.17 Lettura facoltativa di `nanochat`

Si può passare direttamente agli [esperimenti](#esperimenti-byte).
La lettura serve a confrontare il contratto di MiniLLM con quello di
un progetto che usa già il raggruppamento dei byte.

Il tokenizer di `nanochat` è più avanzato, ma presenta la stessa interfaccia
concettuale. Prendiamo in esame la classe `RustBPETokenizer` nel file
`nanochat/nanochat/tokenizer.py`.

Nel metodo `encode` compare questa chiamata.

```python
ids = self.enc.encode_ordinary(text)
```

Il risultato è ancora una sequenza di interi. La differenza è che
`encode_ordinary` può raggruppare più byte in un solo token BPE.

Il metodo `decode` delega il lavoro allo stesso oggetto.

```python
def decode(self, ids):
    return self.enc.decode(ids)
```

Ritroviamo lo stesso percorso di MiniLLM.

```text
testo -> ID -> testo
```

Il file `nanochat/tests/test_tokenizer.py` contiene una prova di andata
e ritorno.

```python
def test_encode_decode_roundtrip(tokenizer):
    for text in [
        "hello world",
        "naïve café 你好 🙂",
        "unseen tokens: zqxjkv",
    ]:
        ids = tokenizer.encode(text)
        assert tokenizer.decode(ids) == text
```

La raccolta di testi contiene caratteri diversi e anche sequenze poco comuni per verificare
che il tokenizer non perda informazioni.

Per ora basta riconoscere `encode`, `decode`, gli ID e il test di andata
e ritorno. Riprenderemo il raggruppamento dei byte nel passo 1.2, i token
speciali nel passo 1.3 e la rappresentazione delle conversazioni più avanti.

#### Eseguire il test Python di riferimento

Se l'ambiente CPU/dev è già installato, si può eseguire anche il test
originale con il seguente comando dalla cartella `nanochat/`.

```bash
python -B -m pytest -p no:cacheprovider tests/test_tokenizer.py -v
```

Le opzioni `-B` e `-p no:cacheprovider` evitano le cache di Python e pytest.
L'opzione `-v` mostra il nome di ogni test.

:::{warning}
Se mancano le dipendenze, è meglio evitare di avviare automaticamente
l'intera pipeline `runcpu.sh`. La creazione dell'ambiente con
`uv sync --frozen --extra cpu --group dev` usa la rete e può scaricare
centinaia di MB, soprattutto per PyTorch. Il test C++ del passo 1.1 non richiede
questo download e può essere completato indipendentemente.
:::

(esperimenti-byte)=
### 1.1.18 Esperimenti guidati

Procediamo con un esperimento alla volta. Prima annotiamo la previsione,
poi modifichiamo il demo o aggiungiamo un test.

#### Esperimento A — ASCII

Quali ID ci aspettiamo per `ABC`? Verifichiamo che siano `[65, 66, 67]`.

#### Esperimento B — Un accento

Che differenza ci aspettiamo nel numero di token fra `e` ed `é`?
La prima lettera ne produce uno, la seconda nella forma composta `U+00E9`
ne produce due.

#### Esperimento C — Emoji

Proviamo con `🙂🙂`. Ogni emoji usa quattro byte UTF-8. Controlliamo che il
`ByteTokenizer` produca otto token.

#### Esperimento D — Nessuna normalizzazione

Creiamo due stringhe con `"\u00E9"` e `"e\u0301"`. Gli ID saranno
identici? Confrontiamo il risultato con la figura del passo 1.1.8.

#### Esperimento E — Errore controllato

Cosa succede se eseguiamo `tokenizer.decode({65, 256, 66})` dentro un
blocco `try`? In quale posizione si verifica l'errore e perché la
funzione non restituisce una stringa parziale?

### 1.1.19 Errori concettuali comuni

**“Un token è una parola.”**

Non necessariamente. In questo passo è un byte. Con BPE potrà contenere più
byte e spesso soltanto una parte di parola.

**“Unicode e UTF-8 sono la stessa cosa.”**

Unicode definisce i punti di codice. UTF-8 stabilisce come rappresentarli in byte.

**“`std::string::size()` conta le lettere.”**

Conta i `char`, che per una stringa UTF-8 corrispondono ai byte, non ai code
point o ai simboli percepiti dall'utente.

**“L'ID 65 significa sempre A.”**

Soltanto nel nostro vocabolario, perché abbiamo scelto ID uguale al valore del
byte. Gli ID dipendono dal tokenizer.

**“Se il testo stampato sembra uguale, il test è sufficiente.”**

No. La verifica decisiva confronta lunghezza e contenuto byte-per-byte.

**“Il tokenizer capisce il significato dell'emoji.”**

No. In questa fase conserva soltanto quattro valori numerici. Il significato
non è incorporato nel token ID.

### 1.1.20 Criterio di completamento

La lista aiuta a capire che cosa riprendere prima di proseguire.

- [ ] Annotare una previsione per `naïve café 你好 🙂` prima di guardare
      l'output.
- [ ] Distinguere bit, byte, code point, UTF-8, token e token ID.
- [ ] Spiegare perché `A`, `é`, `你` e `🙂` occupano quantità diverse di byte.
- [ ] Spiegare perché il ByteTokenizer ha un vocabolario di 256 token.
- [ ] Seguire una singola iterazione dei cicli di `encode` e `decode`.
- [ ] Motivare la conversione a `unsigned char`.
- [ ] Verificare che il demo ricostruisca esattamente la frase di prova.
- [ ] Controllare che i test C++ passino per ASCII, accenti, CJK, emoji e byte zero.
- [ ] Verificare che `decode` rifiuti un ID maggiore di 255.
- [ ] Ritrovare le tre coppie che iniziano per `97` negli ID di `abacaba`.

Proviamo infine a rispondere senza consultare gli appunti.

1. Perché partire dai byte garantisce la copertura di qualunque testo UTF-8?
2. Perché `é` produce due token nel ByteTokenizer?
3. Perché un token non coincide necessariamente con una parola?
4. Quale informazione possiede realmente il token ID 195?
5. Che cosa dimostra `decode(encode(x)) == x` e che cosa non dimostra?

Per la quinta domanda, il round trip dimostra che abbiamo conservato i byte.
La compressione e la qualità delle previsioni richiederanno prove diverse. Questi sono
problemi successivi.

### 1.1.21 Risultato da conservare nel diario

Nel diario è utile riassumere il risultato con parole proprie. Ecco un
possibile esempio.

> Una stringa Unicode viene memorizzata come byte secondo una codifica come
> UTF-8. Il ByteTokenizer assegna a ogni byte il token ID con lo stesso valore,
> quindi ha 256 token e può conservare qualunque testo UTF-8. I caratteri
> possono occupare più byte, perciò token e caratteri non coincidono. La
> correttezza si verifica ricostruendo esattamente gli stessi byte con
> `decode(encode(x))`.

Annotiamo anche una previsione confermata, una domanda aperta e il comando
usato per i test. Se abbiamo incontrato un errore, aggiungiamo la spiegazione
della sua causa.

Nel passo 1.2 vedremo come BPE sostituisce sequenze frequenti di byte
con singoli token, accorciando l'input senza perdere la possibilità
di ricostruirlo.
