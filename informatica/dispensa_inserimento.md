[← Indice delle dispense](indice.md)

# Dispensa: l'inserimento in un elenco ordinato

10 novembre 2026

Un **elenco** è un array `v` di capacità `N` in cui sono usati i primi `n` elementi, da `v[0]` a `v[n - 1]`, con `n <= N`. In un **elenco ordinato** i valori sono in ordine crescente, e un inserimento deve lasciarli in ordine.

L'inserimento ordinato si costruisce con due mattoni: la **ricerca del posto** (dove andrebbe messo il valore) e lo **shift** (fare posto). C'è anche una strada più semplice da scrivere: mettere il valore in fondo e poi riordinare tutto. Cancellazione e modifica sono trattate in una dispensa a parte, così come la creazione di nuovi elenchi (filtraggio, fusione, operazioni sugli insiemi).

<a id="s1"></a>

## 1. Mappa: come si inserisce un valore

<p align="center">
  <img src="img/mappa_inserimento.png" alt="Mappa concettuale dell'inserimento: cercare il posto e fare spazio, oppure inserire in coda e riordinare" width="900">
</p>

Le due strade portano allo stesso risultato, un elenco di `n + 1` elementi ancora ordinato, ma con un lavoro molto diverso:

| | Cerco il posto e faccio spazio | Metto in coda e riordino |
| --- | --- | --- |
| Idea | trovo il primo elemento maggiore di `x`, sposto in su quelli da lì in poi, metto `x` nel buco | `v[n] = x; n++;` e poi ordino tutto l'elenco |
| Cosa serve | ricerca (sequenziale o binaria) + shift a destra | un algoritmo di ordinamento (qui il bubble sort) |
| Lavoro | al massimo `n` confronti e `n` shift | un ordinamento completo: molti più confronti |
| Quando conviene | quasi sempre, per un valore alla volta | se si aggiungono molti valori e si ordina una volta sola |

Gli esempi usano l'elenco `1 3 5 6 8` (con `N = 8`) e, per la ricerca binaria, l'elenco di dieci valori `2 5 8 12 16 23 38 56 72 91`.

<a id="s2"></a>

## 2. Trovare il punto di inserimento

Il **punto di inserimento** di `x` è la posizione del **primo elemento maggiore o uguale a `x`**: è lì che `x` va messo perché l'elenco resti ordinato. Se `x` è più grande di tutti, il punto di inserimento è `n`, una posizione oltre l'ultimo.

### Quali sono i posti possibili

In un elenco di `n` elementi i posti in cui `x` può andare sono `n + 1`: prima del primo, tra due elementi vicini (`n - 1` posti) e dopo l'ultimo, in coda. Non servono regole diverse per ciascuno: li trova tutti una **regola sola**.

> Il posto giusto è la posizione del **primo elemento non minore di `x`**; se non ce n'è nessuno, è `n`.

Sull'elenco `1 3 5 6 8` (`n = 5`):

| Caso | Quando | Esempio | Posto | Shift (`n - posto`) |
| --- | --- | --- | --- | --- |
| In testa | `x <= v[0]` | `x = 0` | 0 | 5, tutti |
| In mezzo | `v[posto - 1] < x <= v[posto]` | `x = 4` | 2 | 3 |
| In coda | `x > v[n - 1]` | `x = 9` | 5, cioè `n` | 0 |
| Già presente | `v[posto] == x` | `x = 5` | 2, prima della copia esistente | 3 |
| Elenco vuoto | `n == 0` | qualsiasi | 0, in testa e in coda insieme | 0 |
| Elenco pieno | `n == N` | — | — | l'inserimento va rifiutato |

Gli ultimi tre non sono posti nuovi ma situazioni da tenere presenti. Un valore già presente va **prima** delle copie che ci sono, perché la regola cerca il primo elemento *non minore*; se si vuole metterlo dopo, si usa l'upper bound (più avanti in questa sezione). Con l'elenco vuoto le ricerche non fanno nessun giro e danno 0, quindi non serve un caso speciale. L'elenco pieno, invece, la ricerca non lo vede: il posto esiste, ma manca la cella libera per lo shift, e va controllato **prima** di inserire (sezione 3).

### Con la ricerca sequenziale

Si scorre l'elenco finché i valori sono minori di `x`:

```cpp
int j;
for (j = 0; j < n && v[j] < x; j++)
    ;                                     // avanza finché v[j] < x
// j è il punto di inserimento; se j < n && v[j] == x, x c'è già
```

La condizione del `for` ha due parti, con ruoli diversi:

- `j < n` è la **guardia di fine corsa**: impedisce di andare oltre l'ultimo elemento (in letteratura si parla di *condizione di guardia*, o di *controllo dei limiti*; in inglese *bounds check*);
- `v[j] < x` è la **condizione di avanzamento** (o di permanenza nel ciclo): `j` va avanti finché il valore la rispetta.

All'uscita `j` è il **primo indice che rompe la condizione di avanzamento** (o di permanenza), cioè l'indice successivo all'ultimo valore minore di `x`: è il punto di inserimento. Con `1 3 5 6 8` e `x = 4` il ciclo si ferma su `v[2] = 5`: il 4 va in `v[2]`. Se `x` è più grande di tutti, `j` si ferma sul fine corsa, `n`. La guardia va scritta per prima: con `j == n` la valutazione a corto circuito evita di leggere `v[n]`.

In letteratura l'indice in cui, in un elenco ordinato, la condizione smette di valere si chiama **punto di partizione** (*partition point*): separa i valori che la rispettano da quelli che non la rispettano.

### Con la ricerca binaria: il lower bound

La ricerca binaria del **valore esatto** usa un intervallo **chiuso** `v[inf..sup]`, con `sup = n - 1`, `while (inf <= sup)` e gli aggiornamenti `inf = med + 1` e `sup = med - 1`; si ferma appena trova `x`.

Per il punto di inserimento, detto **lower bound**, si usa una seconda forma, con l'intervallo **semiaperto** `v[inf..sup-1]`: `sup` indica la prima posizione **esclusa**, e all'inizio vale `n`, una posizione oltre l'ultimo elemento.

```cpp
int inf = 0, sup = n;                     // sup = n e non n - 1: il posto può essere n,
                                          // dopo l'ultimo (in coda)
                                          // con n == 0 (elenco vuoto) inf == sup == 0:
                                          // il ciclo non parte e il posto è 0
while (inf < sup) {                       // < e non <=: si cerca un posto, che c'è sempre;
                                          // ci si ferma quando resta un solo candidato
    int med = (inf + sup) / 2;
    if (v[med] < x)
        inf = med + 1;                    // v[med] è troppo piccolo: il posto è dopo med
    else
        sup = med;                        // v[med] >= x: med può essere il posto, lo tengo
                                          // (con med - 1 lo perderei)
}
// qui inf == sup: è il lower bound, cioè il punto di inserimento di x
int posto = inf;                          // il risultato è inf, NON med (vedi sotto)
bool trovato = (inf < n && v[posto] == x); // inf < n per primo: se il posto è in coda,
                                          // v[n] non fa parte dell'elenco
```

Quando `v[med] >= x` non si scrive `sup = med - 1`: `med` potrebbe essere proprio il posto cercato, quindi va tenuto tra i candidati. Il ciclo non si ferma quando incontra `x`, ma va avanti finché resta **un solo candidato** (`inf == sup`).

<p align="center">
  <img src="img/ricerca_binaria_lower_bound.gif" alt="Animazione: lower bound di 40 (punto di inserimento 7) e di 56 (trovato in 7) con while inf < sup">
</p>

| Giro | `inf` | `sup` | `med` | `v[med]` | `x = 40` | Nuovo intervallo |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 10 | 5 | 23 | 23 < 40 | `inf = 6`: candidati `v[6..9]` |
| 2 | 6 | 10 | 8 | 72 | 72 >= 40 | `sup = 8`: candidati `v[6..7]` |
| 3 | 6 | 8 | 7 | 56 | 56 >= 40 | `sup = 7`: candidato `v[6]` |
| 4 | 6 | 7 | 6 | 38 | 38 < 40 | `inf = 7`: `inf == sup`, fine |

Il risultato è 7: il 40 andrebbe inserito in `v[7]`, prima del 56. Cercando `x = 56` i giri sono gli stessi e il risultato è ancora 7, ma questa volta `v[7] == 56`: trovato. Nel giro 3 la ricerca incontra il 56 ma non si ferma, perché non sa ancora se c'è un altro 56 più in basso.

#### Perché il risultato è `inf` e non `med`

Nella ricerca del valore esatto il risultato è `med`: ci si ferma nel giro in cui `v[med] == x`, e la posizione trovata è proprio quella appena guardata. Nel lower bound non è così, e il risultato va letto in `inf`.

I due indici hanno ruoli diversi:

- `inf` e `sup` **delimitano i candidati**: il posto giusto sta sempre tra `inf` e `sup`, e a ogni giro l'intervallo si stringe;
- `med` è solo **il punto in cui si guarda** in quel giro, per decidere quale metà tenere.

Quando il ciclo finisce, `inf == sup`: è rimasto un solo candidato, e quello è il posto. `med`, invece, è il punto guardato **nell'ultimo giro**, prima dell'ultimo aggiornamento, e non è detto che sia il posto. Nella tabella con `x = 40` l'ultimo `med` vale 6, ma il posto è 7: nel giro 4 si è visto che `v[6] = 38` è troppo piccolo, e `inf` è passato a 7.

Ci sono poi due casi in cui `med` non potrebbe mai essere la risposta:

- **in coda**: se `x` è più grande di tutti il posto è `n`, ma `med` è sempre minore di `sup`, quindi non vale mai `n`;
- **elenco vuoto**: con `n == 0` il ciclo non fa nessun giro e `med` non viene nemmeno calcolato; `inf` vale 0, che è il posto giusto.

Per questo, dopo il ciclo, si scrive `posto = inf` (oppure `sup`, che ha lo stesso valore).

Per seguire la ricerca passo per passo, divisa nelle sue tre fasi (inizializzazione, ricerca del posto, risultato) e con l'istruzione attiva evidenziata, apri la [simulazione interattiva](https://sebastianomelita.github.io/ArduinoBareMetal/informatica/simulazione_lower_bound.html). Per ogni fase la simulazione spiega a che cosa serve e a che cosa servono le sue istruzioni. Ci sono già pronti tutti i casi: in mezzo, in testa, in coda, valore già presente ed elenco vuoto.

Le due forme a confronto:

| | Valore esatto | Punto di inserimento (lower bound) |
| --- | --- | --- |
| Intervallo | chiuso, `v[inf..sup]` | semiaperto, `v[inf..sup-1]` |
| Inizializzazione di `sup` | `sup = n - 1`, l'ultimo elemento valido | `sup = n`, una posizione oltre l'ultimo |
| Condizione del ciclo | `while (inf <= sup)` | `while (inf < sup)` |
| Se `v[med] < x` | `inf = med + 1` | `inf = med + 1` |
| Altrimenti | `sup = med - 1` (oppure trovato, se uguale) | `sup = med` |
| Fine del ciclo | trovato, oppure gli indici si **incrociano** (`inf > sup`) | gli indici **coincidono** (`inf == sup`) |
| Risultato | `pos`, oppure -1 se `x` non c'è | `inf`, il primo elemento `>= x` |
| Uso tipico | sapere se `x` c'è e dove | inserimento ordinato, conteggi |

Le due forme non vanno mescolate. Con `sup = n` e `while (inf < sup)` ma `sup = med - 1`, per esempio, cercando 72 si ottiene 7 invece di 8: con `med - 1` si scarta un candidato che poteva essere quello giusto.

Per gli elenchi molto grandi vale la stessa avvertenza della ricerca del valore esatto: la somma `inf + sup` può superare `INT_MAX`, e allora si usa `med = inf + (sup - inf) / 2`.

### L'upper bound

Cambiando `<` in `<=` nel confronto si ottiene l'**upper bound**, cioè il primo elemento **strettamente maggiore** di `x`:

```cpp
if (v[med] <= x)                          // unica differenza rispetto al lower bound
    inf = med + 1;
else
    sup = med;
```

È il punto di inserimento **dopo** gli eventuali valori uguali a `x`. In un elenco ordinato i valori uguali a `x` stanno tutti tra lower bound e upper bound, quindi la loro differenza è il **numero di occorrenze**: in `1 3 5 5 5 6 8`, con `x = 5`, il lower bound è 2, l'upper bound è 5 e i 5 sono 5 - 2 = 3. Sono proprio le posizioni che servono per cancellare tutte le occorrenze di un valore con un solo shift (dispensa su cancellazione e modifica).

In C++ le due ricerche sono già pronte nella libreria `<algorithm>`: `lower_bound(v, v + n, x) - v` e `upper_bound(v, v + n, x) - v` restituiscono le stesse posizioni.

<a id="s3"></a>

## 3. L'inserimento ordinato

**Definizione.** L'*inserimento ordinato* aggiunge un valore `x` a un elenco ordinato di `n` elementi, mettendolo nella posizione giusta, in modo che l'elenco di `n + 1` elementi sia ancora ordinato.

Le fasi:

1. **controllo dello spazio**: serve almeno una cella libera, cioè `n < N`;
2. **ricerca del posto**: il primo elemento maggiore di `x` (sezione 2);
3. **shift a destra** di una posizione degli elementi da quel posto fino a `v[n - 1]`, **partendo dall'alto**;
4. **inserimento** di `x` nel posto liberato;
5. **aggiornamento** della dimensione: `n++`.

Le fasi 2 e 3 si possono fare insieme, scorrendo l'elenco dall'alto: ogni elemento maggiore di `x` viene subito spostato in su, e ci si ferma al primo non maggiore. Il buco che si crea scende insieme a `j` e resta sempre in `v[j + 1]`.

```cpp
if (n < N) {
    int j;
    for (j = n - 1; j >= 0 && v[j] > x; j--)
        v[j + 1] = v[j];                  // shift a destra: il buco scende
    v[j + 1] = x;                         // x va nel buco
    n++;
}
```

Qui il ciclo scende: `j >= 0` è la **guardia di fine corsa** (non si va sotto `v[0]`) e `v[j] > x` è la **condizione di avanzamento**. All'uscita `j` è il primo indice che, scendendo, rompe la condizione di avanzamento (o di permanenza), oppure -1: `x` va subito sopra, in `v[j + 1]`.

<p align="center">
  <img src="img/inserimento_ordinato.gif" alt="Animazione: inserimento ordinato di 4 nell'elenco 1 3 5 6 8">
</p>

Se il posto è già stato trovato con la ricerca binaria (il lower bound, `posto = inf`), restano solo lo shift e l'inserimento:

```cpp
if (n < N) {                              // elenco pieno: la ricerca troverebbe comunque
                                          // un posto, ma lo shift scriverebbe in v[N]
    for (int i = n; i > posto; i--)       // shift a destra, dall'alto: si parte dalla
        v[i] = v[i - 1];                  // prima cella libera, v[n], e si scende fino
                                          // a posto; in coda (posto == n) nessun giro
    v[posto] = x;                         // x va nel posto liberato
    n++;                                  // un elemento in più
}
```

La ricerca binaria riduce i confronti, ma gli shift restano gli stessi, `n - posto`: nel caso peggiore, inserendo in testa, bisogna spostare tutti gli `n` elementi.

| Caso | Esempio su 1 3 5 6 8 | Posto | Shift |
| --- | --- | --- | --- |
| In mezzo | `x = 4` → 1 3 4 5 6 8 | 2 | 3 |
| In testa | `x = 0` → 0 1 3 5 6 8 | 0 | 5, tutti |
| In coda | `x = 9` → 1 3 5 6 8 9 | 5 | 0 |
| Già presente | `x = 5` → 1 3 5 5 6 8 | 2 (lower bound) oppure 3 (upper bound) | 3 oppure 2 |
| Elenco vuoto | `x = 7` → 7 | 0 | 0 |
| Elenco pieno (`n == N`) | — | — | l'inserimento va rifiutato |

### Un esempio completo: cercare il posto per inserire (lower bound)

Il programma seguente inserisce i valori uno alla volta in un elenco ordinato che parte con 5 elementi, finché non è pieno. A ogni giro del `do-while`:

1. stampa i valori presenti;
2. legge da tastiera il valore `x` da inserire;
3. cerca il posto con la ricerca binaria del **lower bound**: `posto` è il primo elemento non minore di `x`, oppure `n` se `x` è più grande di tutti;
4. avvisa l'utente della posizione di inserimento;
5. fa lo **shift a destra** degli elementi da `posto` in poi, partendo dall'alto, mette `x` nel posto liberato e aumenta `n`.

```cpp
#include <iostream>
using namespace std;

void stampa(int v[], int n) {
    for (int i = 0; i < n; i++)
        cout << v[i] << " ";
    cout << endl;
}

int main() {
    const int N = 8;
    int v[N] = {1, 3, 5, 6, 8};
    int n = 5;                                // elementi presenti
    int x;

    do {
        cout << "elenco: ";
        stampa(v, n);
        cout << "valore da inserire: ";
        cin >> x;

        // 1) ricerca binaria del posto (lower bound): primo elemento >= x, oppure n
        int inf = 0, sup = n;                 // sup = n: il posto può essere in coda
        while (inf < sup) {
            int med = (inf + sup) / 2;
            if (v[med] < x)
                inf = med + 1;                // il posto è dopo med
            else
                sup = med;                    // med può essere il posto, lo tengo
        }
        int posto = inf;                      // il risultato è inf, non med
        cout << x << " va inserito in posizione " << posto << endl;

        // 2) shift a destra da n fino a posto, partendo dall'alto
        for (int i = n; i > posto; i--)
            v[i] = v[i - 1];
        v[posto] = x;                         // 3) inserimento
        n++;                                  // 4) un elemento in più
    } while (n < N);                          // finché c'è spazio

    cout << "elenco pieno: ";
    stampa(v, n);
    return 0;
}
```

Un esempio di esecuzione, che passa per i tre posti tipici (in mezzo, in testa, in coda):

```text
elenco: 1 3 5 6 8
valore da inserire: 4
4 va inserito in posizione 2
elenco: 1 3 4 5 6 8
valore da inserire: 0
0 va inserito in posizione 0
elenco: 0 1 3 4 5 6 8
valore da inserire: 9
9 va inserito in posizione 7
elenco pieno: 0 1 3 4 5 6 8 9
```

Rispetto all'esempio della [dispensa sulla ricerca](dispensa_ricerca.md) (sezione 4), che cerca un valore per cancellarlo, cambiano tre cose:

- la ricerca non restituisce mai -1: il posto **c'è sempre**, anche quando `x` non è nell'elenco;
- la ricerca è il lower bound (`sup = n`, `while (inf < sup)`, `sup = med`) e il risultato si legge in `inf`, non in `med` (sezione 2);
- dopo la ricerca c'è uno shift a **destra** dall'alto, invece che a sinistra dal basso.

Il `do-while` esegue il corpo almeno una volta: qui va bene perché l'elenco parte con 5 elementi su 8, ma se potesse partire pieno bisognerebbe controllare `n < N` anche dentro il ciclo (sezione 7). La stessa ricerca si può seguire passo per passo nella [simulazione interattiva](https://sebastianomelita.github.io/ArduinoBareMetal/informatica/simulazione_lower_bound.html).

<a id="s4"></a>

## 4. Inserimento in coda e riordino con un sort

C'è un modo più semplice da scrivere, che non richiede di cercare il posto: il nuovo valore si mette **sempre in coda**, come in un elenco non ordinato, e poi si **riordina** tutto l'elenco con un algoritmo di ordinamento già noto. Qui si usa il bubble sort con la bandierina `scambiato`, che si ferma appena una passata non fa scambi.

```cpp
if (n < N) {
    v[n] = x;                             // 1) x va in coda
    n++;                                  // 2) un elemento in più
    bool scambiato = true;                // 3) bubble sort con la bandierina
    for (int i = 0; i < n - 1 && scambiato; i++) {
        scambiato = false;
        for (int j = 0; j < n - 1 - i; j++)
            if (v[j] > v[j + 1]) {
                int t = v[j];             // scambio v[j] e v[j + 1]
                v[j] = v[j + 1];
                v[j + 1] = t;
                scambiato = true;
            }
    }
}
```

Dopo `v[n] = x` l'elenco è ordinato tranne l'ultimo elemento. Il bubble sort lo riporta in ordine: a ogni passata il 4 scende di una posizione, perché viene scambiato con il valore più grande che gli sta davanti, finché non trova il suo posto. L'ultima passata non fa scambi e la bandierina ferma l'ordinamento.

<p align="center">
  <img src="img/inserimento_coda_bubble.gif" alt="Animazione: inserimento in coda di 4 nell'elenco 1 3 5 6 8, poi bubble sort con la bandierina">
</p>

Il risultato è lo stesso dell'inserimento ordinato, ma il lavoro no:

| `x` su 1 3 5 6 8 | Inserimento ordinato (sezione 3) | In coda + bubble sort |
| --- | --- | --- |
| 4 (in mezzo) | 4 confronti, 3 shift | 14 confronti, 3 scambi, 4 passate |
| 0 (in testa) | 5 confronti, 5 shift | 15 confronti, 5 scambi, 5 passate |
| 9 (in coda) | 1 confronto, 0 shift | 5 confronti, 0 scambi, 1 passata |

Ogni scambio, poi, costa tre assegnamenti, mentre uno shift ne costa uno solo. Inserire in coda e riordinare è quindi **più semplice da scrivere** (si riusa un ordinamento già pronto) ma **fa più lavoro**, e la differenza cresce con la lunghezza dell'elenco. Diventa conveniente quando si devono aggiungere **molti valori**: si mettono tutti in coda e si ordina **una volta sola** alla fine, invece di fare un inserimento ordinato per ciascuno.

### Un esempio completo: inserire in coda e riordinare

Il programma seguente fa lo stesso lavoro dell'esempio della sezione 3, ma senza cercare il posto: ogni valore viene messo in coda e poi l'elenco viene riordinato. Il bubble sort con la bandierina è scritto in una **funzione** `ordina`, come `stampa`: riceve l'array e il numero di elementi, ordina i primi `n` e restituisce il numero di passate fatte. Il programma stampa l'elenco iniziale una volta sola, prima del ciclo. Poi, a ogni giro del `do-while`:

1. legge da tastiera il valore `x` da inserire;
2. mette `x` **in coda**, in `v[n]`, e aumenta `n`: non serve nessuna ricerca, perché il posto è sempre `n`;
3. chiama `ordina(v, n)` per riordinare l'elenco e stampa quante passate sono servite;
4. stampa l'**elenco ordinato**, che è anche l'elenco di partenza del giro successivo.

```cpp
#include <iostream>
using namespace std;

void stampa(int v[], int n) {
    for (int i = 0; i < n; i++)
        cout << v[i] << " ";
    cout << endl;
}

// bubble sort con la bandierina: ordina i primi n elementi di v
// e restituisce il numero di passate fatte
int ordina(int v[], int n) {
    bool scambiato = true;
    int passate = 0;
    for (int i = 0; i < n - 1 && scambiato; i++) {
        scambiato = false;                    // nessuno scambio, per ora
        for (int j = 0; j < n - 1 - i; j++)
            if (v[j] > v[j + 1]) {            // coppia fuori ordine
                int t = v[j];                 // scambio v[j] e v[j + 1]
                v[j] = v[j + 1];
                v[j + 1] = t;
                scambiato = true;
            }
        passate++;
    }
    return passate;
}

int main() {
    const int N = 8;
    int v[N] = {1, 3, 5, 6, 8};
    int n = 5;                                // elementi presenti
    int x;

    cout << "elenco: ";
    stampa(v, n);

    do {
        cout << "valore da inserire: ";
        cin >> x;

        // 1) inserimento in coda: nessuna ricerca, il posto è sempre n
        v[n] = x;
        n++;                                  // 2) un elemento in più, PRIMA di ordinare

        // 3) riordino: la funzione modifica direttamente v
        int passate = ordina(v, n);
        cout << "passate: " << passate << endl;
        cout << "elenco ordinato: ";
        stampa(v, n);                         // 4) stampa l'elenco già ordinato
    } while (n < N);                          // finché c'è spazio

    cout << "elenco pieno" << endl;
    return 0;
}
```

Un esempio di esecuzione, con gli stessi valori dell'esempio della sezione 3 (in mezzo, in testa, in coda):

```text
elenco: 1 3 5 6 8
valore da inserire: 4
passate: 4
elenco ordinato: 1 3 4 5 6 8
valore da inserire: 0
passate: 6
elenco ordinato: 0 1 3 4 5 6 8
valore da inserire: 9
passate: 1
elenco ordinato: 0 1 3 4 5 6 8 9
elenco pieno
```

L'elenco finale è identico a quello dell'esempio della sezione 3. Rispetto a quel programma cambiano tre cose:

- non c'è la ricerca del posto: `x` va **sempre in `v[n]`**, come in un elenco non ordinato;
- al posto dello shift a destra c'è la chiamata a `ordina`, cioè un **ordinamento completo**, che sistema `x` con una serie di scambi;
- il numero di passate dipende da quanto `x` deve scendere: con `x = 0`, che va in testa, ne servono 6 (ogni passata lo sposta di una sola posizione); con `x = 9`, già al posto giusto, ne basta una, quella senza scambi che ferma la bandierina.

Due osservazioni sulla funzione `ordina`:

- l'array viene **modificato direttamente**: in C++ un array passato a una funzione non viene copiato, la funzione lavora sulle stesse celle di `main`. Per questo `ordina` non deve restituire l'array ordinato, e il valore di ritorno resta libero per il numero di passate;
- va chiamata con `n` **già aumentato**: con `ordina(v, n)` prima di `n++` il valore appena messo in coda resterebbe fuori dall'ordinamento (sezione 7).

Anche qui il `do-while` va bene solo perché l'elenco parte con 5 elementi su 8: se potesse partire pieno, `v[n] = x` scriverebbe in `v[N]`, fuori dall'array (sezione 7).

<a id="s5"></a>

## 5. Ordinato o non ordinato?

Tenere un elenco ordinato ha un costo: ogni inserimento richiede degli shift. In un elenco **non** ordinato, invece, inserire costa pochissimo, perché l'ordine non va rispettato:

```cpp
// elenco NON ordinato: inserimento in coda, nessuno shift
v[n] = x;
n++;
```

| Operazione | Elenco non ordinato | Elenco ordinato |
| --- | --- | --- |
| Ricerca | esaustiva: `n` confronti se `x` non c'è | binaria: circa `log₂ n` confronti |
| Inserimento | in coda: 1 assegnamento | ricerca del posto + fino a `n` shift (oppure in coda + riordino) |
| Valori in ordine, minimo e massimo | richiedono un ordinamento o una scansione | già pronti: `v[0]` e `v[n - 1]` |

La scelta dipende dall'uso: se l'elenco si consulta molto più spesso di quanto si modifica, conviene tenerlo ordinato; se si aggiungono molti valori e si cerca raramente, può convenire lasciarlo in disordine e, se serve, ordinarlo una volta sola.

<a id="s6"></a>

## 6. Riepilogo

| Operazione | Fase di ricerca | Spostamenti nel caso peggiore | Attenzione a |
| --- | --- | --- | --- |
| Punto di inserimento, sequenziale | fino a `n` confronti | — | `j < n` per primo |
| Punto di inserimento, binaria (lower bound) | circa `log₂ n` confronti | — | `sup = n`, `inf < sup`, `sup = med` |
| Inserimento ordinato | ricerca del posto | `n` shift a destra, dall'alto | `n < N`, poi `n++` |
| Inserimento in coda + bubble sort | nessuna | un ordinamento completo | `n < N`; più lavoro, codice più semplice |

<a id="s7"></a>

## 7. Errori tipici

| Errore | Effetto | Correzione |
| --- | --- | --- |
| Ricerca del posto con `v[j] < x && j < n` | se `x` è più grande di tutti si legge `v[n]` | `j < n && v[j] < x` |
| Lower bound (`sup = n`, `inf < sup`) con `sup = med - 1` | si scarta un candidato che poteva essere quello giusto: cercando 72 si ottiene 7 invece di 8 | `sup = med` |
| Lower bound con `inf = med` | quando `inf` e `sup` sono vicini l'intervallo non si riduce più: ciclo infinito | `inf = med + 1` |
| Lower bound: usare `med` come posto dopo il ciclo | `med` è l'ultimo punto guardato, non il posto: con `x = 40` dà 6 invece di 7; in coda non vale mai `n` | `posto = inf` |
| Lower bound con `sup = n - 1` | se `x` è più grande di tutti il risultato è `n - 1` invece di `n`: il valore finisce prima dell'ultimo | `sup = n` |
| Inserimento senza controllare `n < N` | scrittura oltre la fine dell'array | `if (n < N)` |
| Ciclo `do { } while (n < N)` con l'elenco che può partire pieno | il corpo viene eseguito almeno una volta: lo shift scrive in `v[N]` | controllare `n < N` anche dentro il ciclo, oppure usare `while` |
| Shift a destra partendo dal basso | un valore viene copiato su tutta la parte spostata | lo shift a destra parte dall'alto |
| Dimenticare `n++` | il valore inserito resta fuori dall'elenco | aggiornare `n` alla fine |
| In coda + sort: ordinare con `n` vecchio (prima di `n++`) | il valore appena messo in coda resta fuori dall'ordinamento | `n++` prima del sort |
