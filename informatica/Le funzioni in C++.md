# Le funzioni in C++

Dispensa per la classe terza – ITI Informatica · Dec 16, 2026 · @Emilio

## 1. Che cos'è una funzione

Una **funzione** è un blocco di istruzioni con un nome, che svolge un compito preciso e può essere richiamato ("chiamato") quante volte si vuole da altre parti del programma. Può ricevere dei dati in ingresso (i **parametri**) e può restituire un risultato (il **valore di ritorno**).

Abbiamo già usato funzioni senza saperlo: `main()` è una funzione, e lo sono anche `sqrt()`, `pow()` e `abs()` della libreria `<cmath>`. In questa dispensa impariamo a scriverne di nostre.

### Perché usare le funzioni

- **Scomposizione del problema (approccio top-down):** un problema grande si divide in sottoproblemi più piccoli, ciascuno risolto da una funzione.
- **Riutilizzo del codice:** un'operazione scritta una volta sola si richiama ogni volta che serve, senza copiare e incollare.
- **Leggibilità:** un `main` fatto di chiamate come `leggiVoti()`, `calcolaMedia()`, `stampaRisultati()` si legge come un elenco di passi.
- **Manutenzione:** se c'è un errore, si corregge in un solo punto.
- **Lavoro in gruppo e test:** ogni funzione si può scrivere e provare separatamente.

### Un primo esempio

Senza funzioni, per calcolare l'area di tre rettangoli dovremmo ripetere tre volte la stessa formula. Con una funzione:

```cpp
#include <iostream>
using namespace std;

// Definizione della funzione
double areaRettangolo(double base, double altezza) {
    return base * altezza;
}

int main() {
    cout << areaRettangolo(3, 4) << endl;     // 12
    cout << areaRettangolo(2.5, 10) << endl;  // 25
    cout << areaRettangolo(7, 1.5) << endl;   // 10.5
    return 0;
}
```

La formula è scritta una volta sola; a ogni chiamata cambiano solo i valori passati.

## 2. Struttura di una funzione

Ogni funzione ha tre momenti: si **dichiara** (prototipo), si **definisce** (si scrive il corpo) e si **chiama** (si usa).

### 2.1 La definizione

```cpp
tipo_di_ritorno nomeFunzione(tipo1 param1, tipo2 param2, ...) {
    // corpo: istruzioni
    return valore;   // se il tipo di ritorno non è void
}
```

| Elemento | Significato | Esempio |
| --- | --- | --- |
| Tipo di ritorno | Tipo del valore restituito; `void` se non restituisce nulla | `int`, `double`, `bool`, `void` |
| Nome | Identificatore della funzione, meglio se un verbo | `calcolaMedia`, `isPari` |
| Lista dei parametri | Variabili che ricevono i dati in ingresso; può essere vuota `()` | `(int a, int b)` |
| Corpo | Istruzioni tra parentesi graffe | `{ ... }` |
| `return` | Termina la funzione e restituisce il valore al chiamante | `return a + b;` |

### 2.2 I parametri: a che cosa servono

I **parametri** sono il canale attraverso cui una funzione **riceve dal chiamante i dati** su cui lavorare e, quando serve, gli **restituisce dei risultati**. Il loro scopo è rendere la funzione **generale**: lo stesso codice, scritto una sola volta, lavora su dati diversi a ogni chiamata.

Si capisce bene confrontando tre versioni della stessa funzione:

```cpp
// 1. SENZA parametri: calcola sempre la stessa area
double areaFissa() {
    return 3 * 4;              // sempre 12
}

// 2. CON variabili globali: funziona, ma dipende dai nomi usati nel programma
double base, altezza;
double areaGlobale() {
    return base * altezza;
}

// 3. CON parametri: generale, indipendente, riutilizzabile
double area(double b, double h) {
    return b * h;
}
// area(3, 4)  area(2.5, 10)  area(x, y)  area(lato, lato) ...
```

La prima versione è inutile appena cambiano i dati. La seconda funziona solo se nel programma esistono variabili globali con quei nomi, e qualsiasi funzione può modificarle per errore. La terza riceve i dati dal chiamante e funziona ovunque.

I parametri servono quindi a:

1. **Generalità e riuso.** La funzione risolve un tipo di problema, non un caso particolare: `area(b, h)` calcola l'area di qualsiasi rettangolo.
2. **Indipendenza.** La funzione non deve conoscere i nomi delle variabili del chiamante e non usa variabili globali: si può copiare in un altro programma senza modifiche.
3. **Interfaccia chiara.** L'intestazione dichiara di quali dati ha bisogno la funzione e di che tipo sono, come un contratto. Chi la usa non deve leggere il corpo: la tratta come una **scatola nera**.
4. **Comunicazione nei due sensi.** I parametri portano dati **in ingresso** e, se passati per riferimento, riportano risultati **in uscita**. Questo supera il limite di `return`, che restituisce un solo valore.

A seconda della direzione in cui viaggiano i dati, si sceglie il tipo di passaggio (capitoli 4 e 5):

| Ruolo del parametro | Direzione dei dati | Come si dichiara | Esempio |
| --- | --- | --- | --- |
| Ingresso | chiamante → funzione | per valore, oppure `const &` | `int dividendo` |
| Uscita | funzione → chiamante | per riferimento `&` | `int &quoziente` |
| Ingresso e uscita | nei due sensi | per riferimento `&` | `int &n` in `aggiungi(v, n, x)` |

*Diagram: I parametri collegano il chiamante alla funzione, in entrata e in uscita (scopo dei parametri · ingresso e uscita tra chiamante e funzione)*

Nello schema, `main` passa a `dividi` due dati di ingresso (17 e 5) e due variabili da riempire (`q` e `r`). La funzione non sa come si chiamano nel `main`: lavora con i suoi nomi `dividendo`, `divisore`, `quoziente` e `resto`, e tramite i riferimenti i risultati arrivano in `q` e `r`.

**Parametri formali e parametri attuali.**

- I **parametri formali** sono le variabili scritte nell'intestazione della funzione (`base`, `altezza`).
- I **parametri attuali** (o *argomenti*) sono i valori o le variabili che si passano al momento della chiamata (`3`, `4`, oppure `b`, `h`).

Al momento della chiamata gli argomenti vengono associati ai parametri formali **in ordine di posizione**: il primo argomento al primo parametro, il secondo al secondo, e così via. Numero e tipi devono corrispondere.

### 2.3 Il prototipo (dichiarazione)

Il compilatore legge il file dall'alto verso il basso: una funzione deve essere conosciuta **prima** di essere chiamata. Se la definizione si trova dopo il `main`, bisogna scrivere prima il **prototipo**: l'intestazione seguita dal punto e virgola.

```cpp
#include <iostream>
using namespace std;

int massimo(int a, int b);   // prototipo (i nomi dei parametri sono facoltativi: int massimo(int, int);)

int main() {
    int x, y;
    cin >> x >> y;
    cout << "Il massimo e' " << massimo(x, y) << endl;  // chiamata
    return 0;
}

int massimo(int a, int b) {  // definizione
    if (a > b)
        return a;
    return b;
}
```

Scrivere i prototipi in cima e le definizioni dopo il `main` è una buona abitudine: chi legge il programma vede subito l'elenco delle funzioni e il `main` resta in evidenza.

### 2.4 L'istruzione return

- `return` restituisce **un solo valore** e termina subito la funzione: le istruzioni successive non vengono eseguite.
- Una funzione può contenere più `return` (per esempio in rami diversi di un `if`), ma ne viene eseguito uno solo.
- Il valore restituito si può usare in un'espressione, assegnare a una variabile o stampare: `int m = massimo(x, y);`
- Se la funzione non è `void`, **ogni** percorso deve terminare con un `return`, altrimenti il risultato è indefinito.

### 2.5 Funzioni void (procedure)

Una funzione `void` esegue un'azione ma non restituisce un valore. Si chiama come istruzione a sé stante. Può usare `return;` senza valore per uscire in anticipo.

```cpp
void stampaLinea(int n) {
    if (n <= 0) return;          // uscita anticipata
    for (int i = 0; i < n; i++)
        cout << '-';
    cout << endl;
}

// nel main:
stampaLinea(20);
```

### 2.6 Classificazione delle funzioni

| Riceve parametri? | Restituisce un valore? | Esempio |
| --- | --- | --- |
| No | No | `void saluta()` – stampa un messaggio fisso |
| Sì | No | `void stampaLinea(int n)` |
| No | Sì | `int leggiPositivo()` – legge da tastiera finché il numero non è positivo |
| Sì | Sì | `int massimo(int a, int b)` |

```cpp
int leggiPositivo() {
    int n;
    do {
        cout << "Inserisci un numero positivo: ";
        cin >> n;
    } while (n <= 0);
    return n;
}

bool isPari(int n) {
    return n % 2 == 0;   // restituisce true o false
}
```

### 2.7 Che cosa succede durante una chiamata: i salti

Il processore esegue le istruzioni una dopo l'altra. Un suo registro, il **program counter** (PC, contatore di programma), contiene l'indirizzo dell'istruzione da eseguire e normalmente avanza alla successiva. Una chiamata di funzione **interrompe la sequenza con due salti**.

1. **Salto di andata (chiamata).** Prima salva sullo stack l'**indirizzo di ritorno**, cioè l'indirizzo dell'istruzione che segue la chiamata. Poi mette nel PC l'indirizzo della prima istruzione della funzione.
2. **Esecuzione del corpo** della funzione, con il suo record di attivazione (paragrafo 3.2).
3. **Salto di ritorno.** Quando si arriva al `return` o alla graffa di chiusura, il processore riprende dallo stack l'indirizzo salvato e lo rimette nel PC. L'esecuzione continua nel chiamante, subito dopo la chiamata.

Nel linguaggio macchina questi salti corrispondono a istruzioni apposite, per esempio `CALL` e `RET` nei processori x86.

*Diagram: Ogni chiamata è un salto di andata e uno di ritorno (salti di chiamata e di ritorno · main con due chiamate a quadrato)*

L'indirizzo di ritorno va salvato perché il codice della funzione è uno solo, ma può essere chiamato da punti diversi: la prima volta deve tornare a 102, la seconda a 105. Se una funzione ne chiama un'altra, gli indirizzi di ritorno si impilano uno sopra l'altro e vengono ripresi in ordine inverso: l'ultimo salvato è il primo usato. Ecco perché si usa una **pila** (stack). Le funzioni inline espanse dal compilatore non fanno nessuno di questi salti (capitolo 11).

## 3. Ambito (scope) e durata delle variabili

Per capire il passaggio dei parametri bisogna prima sapere **dove** una variabile è visibile e **quanto** vive.

### 3.1 Variabili locali

Una variabile dichiarata dentro una funzione (parametri compresi) è **locale**: esiste solo dentro quella funzione, nasce quando la funzione viene chiamata e viene distrutta quando la funzione termina. Due funzioni possono avere variabili con lo stesso nome: sono variabili **diverse**, in zone di memoria diverse.

```cpp
void f() {
    int x = 10;          // x locale di f
    cout << x << endl;   // 10
}

int main() {
    int x = 5;           // x locale di main: è un'altra variabile!
    f();
    cout << x << endl;   // 5
    return 0;
}
```

Una variabile dichiarata dentro un blocco `{ }` (per esempio in un `for`) è visibile solo in quel blocco.

### 3.2 Lo stack delle chiamate

Ogni volta che una funzione viene chiamata, il sistema riserva in una zona di memoria chiamata **stack** (pila) uno spazio, detto *record di attivazione*, che contiene i suoi parametri, le sue variabili locali e l'indirizzo a cui tornare. Quando la funzione termina, quello spazio viene liberato. Per questo le variabili locali non «ricordano» il loro valore tra una chiamata e l'altra.

**Una sola copia del codice, un record per ogni chiamata.** Le istruzioni di una funzione si trovano **una sola volta** nella zona di memoria riservata al codice, qualunque sia il numero di chiamate: ogni chiamata salta sempre allo stesso indirizzo. A ogni chiamata si creano nuovi solo i **dati**, cioè parametri e variabili locali, nel record di attivazione. Per questo due chiamate della stessa funzione non interferiscono: eseguono le stesse istruzioni, ma su variabili diverse.

Lo si vede bene con una funzione **ricorsiva**, cioè che chiama sé stessa:

```cpp
int fattoriale(int n) {
    if (n <= 1) return 1;
    return n * fattoriale(n - 1);
}

// nel main:
int f = fattoriale(3);   // 6
```

*Diagram: Il codice di fattoriale esiste una volta, i suoi dati una volta per chiamata (fattoriale(3) · una copia del codice, un record per chiamata)*

Nel momento in cui `fattoriale(1)` è in esecuzione ci sono tre chiamate attive: tre record, ognuno con la sua `n`, ma una sola copia delle istruzioni. Quando `fattoriale(1)` restituisce 1, il suo record viene liberato e riprende `fattoriale(2)`, che ritrova la sua `n = 2` intatta.

Ci sono tre eccezioni alla regola «una sola copia»: le funzioni **inline** espanse dal compilatore (capitolo 11), le funzioni che il compilatore espande da solo quando ottimizza (`-O2`) e i **template**, per cui il compilatore genera una copia per ogni tipo usato (si studiano più avanti).

### 3.3 Lo stack: il supporto tecnico per le chiamate annidate

Le chiamate sono **annidate** quando una funzione ne chiama un'altra prima di essere terminata: `main` chiama `media`, che a sua volta chiama `somma`. In C++ non si può *definire* una funzione dentro un'altra, ma si può *chiamarla* da dentro un'altra, a qualsiasi profondità. Senza lo stack questo non sarebbe possibile.

> **Definizione.** Una **pila** (in inglese *stack*) è una struttura dati che contiene una sequenza di elementi in cui inserimenti ed estrazioni avvengono **da una sola estremità**, detta **cima** (*top*). L'ultimo elemento inserito è quindi sempre il primo a essere estratto: è la politica **LIFO**, *Last In, First Out*.

Una pila si usa con poche operazioni:

| Operazione | Che cosa fa |
| --- | --- |
| `push(x)` | Inserisce l'elemento `x` in cima |
| `pop()` | Toglie l'elemento in cima |
| `top()` (o `peek()`) | Legge l'elemento in cima senza toglierlo |
| `empty()` | Dice se la pila è vuota |

Si può accedere **solo alla cima**: per raggiungere un elemento più in basso bisogna prima togliere tutti quelli che gli stanno sopra. Due errori tipici sono l'**overflow**, cioè un `push` su una pila già piena, e l'**underflow**, cioè un `pop` su una pila vuota. Esempi di tutti i giorni sono una pila di piatti o di libri e il tasto «Annulla» di un editor, che annulla per prima l'ultima modifica. Il contrario della pila è la **coda** (*queue*, FIFO: *First In, First Out*), dove il primo entrato è il primo a uscire, come alla cassa del supermercato.

Lo **stack di sistema** usato dalle funzioni è una pila di questo tipo: gli elementi sono i record di attivazione, `push` avviene a ogni chiamata e `pop` a ogni `return`.

**Il problema da risolvere.** Mentre `somma` lavora, `media` e `main` sono sospese e devono ritrovare tutto intatto quando riprendono. Ognuna deve conservare tre cose:

- il punto in cui riprendere, cioè l'**indirizzo di ritorno** (paragrafo 2.7);
- i suoi **parametri**;
- le sue **variabili locali**, anche quando hanno lo stesso nome di quelle di un'altra funzione.

C'è poi una regola fissa: le funzioni terminano in **ordine inverso** rispetto a quello in cui sono state chiamate. L'ultima chiamata (`somma`) è la prima a finire, la prima (`main`) è l'ultima. È esattamente il comportamento di una **pila** (*LIFO, Last In First Out*): si aggiunge e si toglie sempre dalla cima, come con una pila di piatti.

**Che cos'è lo stack.** È una zona della memoria RAM riservata al programma e gestita come una pila. Un registro del processore, lo **stack pointer** (SP), indica dov'è la cima. Le operazioni sono due:

- **push**: alla chiamata, il record di attivazione della funzione viene messo in cima;
- **pop**: al `return`, il record in cima viene tolto e la memoria torna disponibile.

L'esempio:

```cpp
int somma(const int v[], int n) {
    int s = 0;
    for (int i = 0; i < n; i++) s += v[i];
    return s;
}

double media(const int v[], int n) {
    int s = somma(v, n);        // chiamata annidata
    return (double) s / n;
}

int main() {
    int voti[3] = {6, 8, 7};
    double m = media(voti, 3);
    cout << m << endl;          // 7
    return 0;
}
```

*Diagram: Lo stack cresce a ogni chiamata e si accorcia a ogni return (stack durante le chiamate annidate · main, media, somma)*

Al passo 3 lo stack è al massimo: tre record, uno sopra l'altro. Le due variabili `s` di `media` e di `somma` non si confondono perché stanno in record diversi. Al passo 4 il record di `somma` viene tolto, e con lui la sua `s` e la sua `i`: per questo una variabile locale non sopravvive al `return`, e non si deve mai restituire l'indirizzo di un array locale (paragrafo 7.9).

**Che cosa contiene un record di attivazione** (detto anche *stack frame*). L'ordine esatto dipende dal compilatore e dal processore.

| Contenuto | A che cosa serve |
| --- | --- |
| Parametri | Copie dei valori (per valore) o indirizzi degli originali (per riferimento e array) |
| Indirizzo di ritorno | Dove riprendere nel chiamante dopo il `return` |
| Variabili locali | Le variabili dichiarate nel corpo della funzione |
| Registri salvati e valore di ritorno | Dati di servizio che il chiamante ritrova intatti |

**Un record di attivazione da vicino.** Prendiamo una funzione con un parametro e una variabile locale, chiamata dal `main` all'indirizzo 101 (indirizzo di esempio, come nel paragrafo 2.7):

```cpp
int quadrato(int x) {
    int r = x * x;
    return r;
}

int main() {
    int a = quadrato(3);   // 101: chiama quadrato   102: a <- risultato
    int b = 0;             // 103
    return 0;
}
```

*Diagram: Lo stack mentre quadrato(3) è in esecuzione (record di attivazione · parametro, indirizzo di ritorno, variabile locale)*

Leggendo lo stack dal basso: prima le variabili del `main`, poi il parametro `x` con la copia di 3, poi l'indirizzo di ritorno 102 salvato dalla chiamata, infine la variabile locale `r`. Lo stack pointer indica la cima. Quando `quadrato` esegue `return`, il processore legge 102 dallo stack e ci salta, le tre celle di `quadrato` vengono tolte e il risultato 9 viene assegnato ad `a`.

> **Definizione.** L'**indirizzo di ritorno** è l'indirizzo di memoria dell'istruzione del chiamante che viene **subito dopo la chiamata**. Viene salvato nello stack al momento della chiamata, con il salto di andata, e viene ripreso dallo stack al `return`, con il salto di ritorno, per continuare l'esecuzione esattamente da quel punto.

Tre caratteristiche da ricordare:

- **Ogni chiamata in corso ha il suo indirizzo di ritorno**, salvato nel proprio record di attivazione accanto alle proprie variabili locali.
- **Dipende da dove avviene la chiamata, non dalla funzione chiamata:** la stessa funzione chiamata da due punti diversi torna in due punti diversi (paragrafo 2.7).
- **Lo salva e lo usa il processore**, con le istruzioni di chiamata e di ritorno: il programmatore non lo scrive e non lo vede nel codice C++.

Nello stack, quindi, ogni record di attivazione contiene **due tipi di informazioni**: le **variabili** della funzione (parametri e variabili locali), che indichiamo con **V**, e l'**indirizzo di ritorno**, che indichiamo con **R**. Con due chiamate annidate, `main` → `F1` → `F2`:

| Record | Variabili | Indirizzo di ritorno |
| --- | --- | --- |
| `main` | V0: variabili di `main` | gestito dal sistema operativo |
| `F1` | V1: parametri e variabili locali di `F1` | R1: istruzione di `main` dopo «chiama F1» |
| `F2` | V2: parametri e variabili locali di `F2` | R2: istruzione di `F1` dopo «chiama F2» |

*Diagram: Per ogni chiamata lo stack conserva le variabili V e l'indirizzo di ritorno R (chiamate annidate · variabili V e indirizzi di ritorno R nello stack)*

I record sono uno sopra l'altro nell'ordine delle chiamate. Ogni R punta al codice della funzione che si trova **sotto** nello stack, cioè al chiamante. Quando `F2` termina, si toglie il suo record (V2 e R2), si salta a R2 e si continua in `F1`. Quando `F1` termina, si toglie V1 e R1, si salta a R1 e si continua nel `main`. Variabili e indirizzi di ritorno escono dallo stack **insieme e nell'ordine inverso** a quello di ingresso.

**Chi gestisce lo stack.**

- Il **compilatore** scrive le istruzioni che, all'inizio e alla fine di ogni funzione, preparano e liberano il record (*prologo* ed *epilogo*).
- Il **processore** le esegue: sposta lo stack pointer e fa i salti di chiamata e di ritorno.
- Il **sistema operativo** riserva lo spazio dello stack all'avvio del programma. Di solito sono pochi megabyte: per esempio 1 MB su Windows e 8 MB su molti sistemi Linux.
- Il **programmatore** non scrive niente: tutto avviene in automatico. Per questo le variabili locali si chiamano anche *automatiche*.

**Vantaggi.** Creare e liberare un record è velocissimo, perché basta spostare lo stack pointer. La memoria si libera da sola al `return`. Ogni chiamata ha le sue variabili, e questo rende possibile la **ricorsione** (paragrafo 3.2): i primi linguaggi, come le prime versioni del FORTRAN, assegnavano a ogni funzione una zona fissa di memoria e per questo non ammettevano funzioni ricorsive.

**Il limite: lo stack overflow.** Lo stack ha una dimensione limitata. Se si riempie, il programma si interrompe con un errore di *stack overflow*. Succede in due casi tipici:

```cpp
// 1. Ricorsione senza caso base: ogni chiamata aggiunge un record, all'infinito
int infinita(int n) {
    return infinita(n + 1);
}

// 2. Array locale enorme: circa 40 MB, più di quanto lo stack possa contenere
void troppoGrande() {
    int v[10000000];
}
```

I grandi array vanno dichiarati globali, `static` o, più avanti nel corso, allocati dinamicamente con `new`.

**Le zone di memoria di un programma.**

| Zona | Contenuto | Quanto dura |
| --- | --- | --- |
| Codice | Istruzioni delle funzioni, una sola copia | Tutta l'esecuzione |
| Dati globali e static | Variabili globali, variabili `static`, costanti | Tutta l'esecuzione |
| Stack | Record di attivazione: parametri, variabili locali, indirizzi di ritorno | Dalla chiamata al `return` |
| Heap | Memoria allocata con `new` (si studia più avanti) | Finché non viene liberata con `delete` |

*Diagram: Lo stack parte dalla fine della memoria e sale verso l'heap (mappa della memoria · indirizzo 0 in alto, stack che sale dal fondo)*

Le zone si leggono dall’indirizzo 0, in alto, verso il basso. All’inizio ci sono il **codice** e i **dati globali e static**, che hanno una dimensione fissa per tutta l’esecuzione. Poi viene l’**heap**, che cresce verso gli indirizzi più alti, cioè verso il basso nello schema. Lo **stack** parte dal fondo della memoria e cresce verso gli indirizzi più bassi: nello schema sale, come la pila degli altri disegni della dispensa. In mezzo resta lo **spazio libero**, in cui stack e heap crescono uno verso l’altro. La disposizione esatta e le dimensioni dipendono dal sistema operativo e dal processore.

### 3.4 Variabili globali

Una variabile dichiarata **fuori** da tutte le funzioni è **globale**: è visibile da ogni funzione e vive per tutta l'esecuzione del programma.

```cpp
int contatore = 0;   // globale

void incrementa() {
    contatore++;      // modifica la globale
}
```

Le variabili globali vanno **evitate**: qualsiasi funzione le può modificare, quindi gli errori sono difficili da trovare e le funzioni non sono più riutilizzabili da sole. Il modo corretto di far comunicare le funzioni è attraverso **parametri e valori di ritorno**, che vediamo nei prossimi capitoli. Fanno eccezione le costanti globali, come `const int MAX = 100;`, che nessuno può modificare.

### 3.5 Variabili locali static (approfondimento)

Una variabile locale dichiarata `static` è visibile solo nella sua funzione, ma **non viene distrutta** al termine: conserva il valore tra una chiamata e l'altra.

```cpp
void contaChiamate() {
    static int n = 0;    // inizializzata una sola volta
    n++;
    cout << "Chiamata numero " << n << endl;
}
// chiamata 3 volte stampa: 1, 2, 3
```

## 4. Passaggio per valore (variabili singole)

Nel passaggio **per valore** la funzione riceve una **copia** dell'argomento. Il parametro formale è una nuova variabile locale, inizializzata con il valore dell'argomento: qualsiasi modifica fatta al parametro dentro la funzione **non** si riflette sulla variabile del chiamante. In C++ è il comportamento predefinito: basta scrivere il tipo e il nome del parametro.

```cpp
void f(int x);   // x riceve una copia
```

### 4.1 Esempio: la modifica non esce dalla funzione

```cpp
#include <iostream>
using namespace std;

void raddoppia(int n) {
    n = n * 2;
    cout << "Dentro la funzione n = " << n << endl;
}

int main() {
    int a = 5;
    raddoppia(a);
    cout << "Nel main a = " << a << endl;
    return 0;
}
```

Output:

```
Dentro la funzione n = 10
Nel main a = 5
```

### 4.2 Che cosa succede in memoria

| Momento | Variabile `a` (main) | Variabile `n` (raddoppia) |
| --- | --- | --- |
| Prima della chiamata | 5 | non esiste |
| All'ingresso in `raddoppia` | 5 | 5 (copia di `a`) |
| Dopo `n = n * 2` | 5 | 10 |
| Dopo il ritorno al main | 5 | distrutta |

`a` e `n` occupano due celle di memoria diverse: cambiare `n` non tocca `a`.

*Diagram: Per valore: la funzione lavora su una copia, a resta 5 (passaggio per valore · memoria durante la chiamata)*

Alla chiamata il valore di `a` viene copiato in `n`, una cella nuova: tutto ciò che la funzione fa su `n` resta nella copia.

### 4.3 Come ottenere un risultato: return

Se vogliamo che il main riceva il valore raddoppiato, la funzione deve **restituirlo** e il chiamante deve assegnarlo:

```cpp
int raddoppia(int n) {
    return n * 2;
}

// nel main:
a = raddoppia(a);   // ora a vale 10
```

### 4.4 Gli argomenti possono essere espressioni

Poiché viene passato solo un valore, l'argomento può essere una costante, una variabile o un'espressione qualsiasi:

```cpp
raddoppia(7);
raddoppia(a + 3);
raddoppia(massimo(x, y));
```

### 4.5 Vantaggi e svantaggi

- **Sicurezza:** la funzione non può modificare per errore i dati del chiamante.
- **Semplicità:** la funzione lavora sulla sua copia come su una variabile locale qualsiasi.
- **Limite:** con `return` si può restituire **un solo** valore.
- **Costo:** per tipi grandi (come `string` lunghe, `struct`, `vector`) fare la copia richiede tempo e memoria.

### 4.6 Casi d'uso tipici

- Funzioni matematiche: `potenza(base, esp)`, `fattoriale(n)`, `area(raggio)`.
- Funzioni di verifica che rispondono sì o no: `isPrimo(n)`, `isBisestile(anno)`, `isVocale(c)`.
- Funzioni di stampa di un dato semplice: `stampaLinea(n)`.
- In generale: quando la funzione deve **leggere** un dato di tipo semplice (`int`, `double`, `char`, `bool`) senza modificarlo.

```cpp
bool isPrimo(int n) {
    if (n < 2) return false;
    for (int d = 2; d * d <= n; d++)
        if (n % d == 0) return false;
    return true;
}

long long fattoriale(int n) {
    long long f = 1;
    for (int i = 2; i <= n; i++)
        f *= i;
    return f;
}
```

In `fattoriale` il parametro `n` è una copia: la funzione potrebbe anche modificarlo (per esempio contando all'indietro con `n--`) senza alcun effetto sulla variabile del chiamante.

## 5. Passaggio per riferimento (variabili singole)

Nel passaggio **per riferimento** la funzione non riceve una copia, ma un **riferimento** (un *alias*, cioè un secondo nome) alla variabile originale del chiamante. Parametro formale e argomento indicano **la stessa cella di memoria**: ogni modifica fatta al parametro modifica la variabile del chiamante. In C++ si ottiene scrivendo il simbolo `&` tra il tipo e il nome del parametro.

```cpp
void f(int &x);   // x è un altro nome per la variabile passata
```

### 5.1 Esempio: la modifica esce dalla funzione

```cpp
#include <iostream>
using namespace std;

void raddoppia(int &n) {   // notare la &
    n = n * 2;
}

int main() {
    int a = 5;
    raddoppia(a);
    cout << "Nel main a = " << a << endl;   // 10
    return 0;
}
```

La chiamata si scrive esattamente come prima, `raddoppia(a)`: è solo l'intestazione della funzione a stabilire il tipo di passaggio.

| Momento | `a` (main) | `n` (raddoppia) |
| --- | --- | --- |
| Prima della chiamata | 5 | non esiste |
| All'ingresso in `raddoppia` | 5 | è `a` (stessa cella) |
| Dopo `n = n * 2` | 10 | è `a`, quindi 10 |
| Dopo il ritorno al main | 10 | il nome `n` sparisce, `a` resta 10 |

*Diagram: Per riferimento: n e a sono la stessa cella, a diventa 10 (passaggio per riferimento · memoria durante la chiamata)*

Con `&` la funzione non riceve una cella propria: `n` è solo un secondo nome per `a`, quindi ogni assegnamento a `n` cambia `a`.

### 5.2 L'esempio classico: scambiare due variabili

La funzione `scambia` deve modificare **entrambe** le variabili del chiamante: con il passaggio per valore è impossibile.

```cpp
// VERSIONE SBAGLIATA: per valore
void scambiaErrato(int a, int b) {
    int temp = a;
    a = b;
    b = temp;      // scambia solo le copie!
}

// VERSIONE CORRETTA: per riferimento
void scambia(int &a, int &b) {
    int temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 3, y = 8;
    scambiaErrato(x, y);
    cout << x << " " << y << endl;   // 3 8  (nessun effetto)
    scambia(x, y);
    cout << x << " " << y << endl;   // 8 3
    return 0;
}
```

### 5.3 Restituire più risultati

Con `return` si restituisce un solo valore. Quando i risultati sono due o più, si usano parametri per riferimento come **parametri di uscita** (output).

```cpp
// Calcola quoziente e resto della divisione intera
void dividi(int dividendo, int divisore, int &quoziente, int &resto) {
    quoziente = dividendo / divisore;
    resto = dividendo % divisore;
}

// Converte secondi in ore, minuti, secondi
void convertiTempo(int totale, int &ore, int &minuti, int &secondi) {
    ore = totale / 3600;
    minuti = (totale % 3600) / 60;
    secondi = totale % 60;
}

int main() {
    int q, r;
    dividi(17, 5, q, r);
    cout << q << " resto " << r << endl;          // 3 resto 2

    int h, m, s;
    convertiTempo(3725, h, m, s);
    cout << h << "h " << m << "m " << s << "s" << endl;  // 1h 2m 5s
    return 0;
}
```

Notare che in `dividi` i primi due parametri sono **di ingresso** (per valore, servono solo da leggere) e gli ultimi due **di uscita** (per riferimento, la funzione ci scrive il risultato).

### 5.4 Parametri di ingresso/uscita

Un parametro per riferimento può anche essere letto **e** modificato: la funzione usa il valore che riceve e lo aggiorna.

```cpp
// Legge un voto e lo aggiunge alla somma; aggiorna anche il conteggio
void aggiungiVoto(double &somma, int &conta) {
    double voto;
    cout << "Voto: ";
    cin >> voto;
    somma += voto;
    conta++;
}

// Funzione di input che riempie una variabile del chiamante
void leggiIntervallo(int &n, int min, int max) {
    do {
        cout << "Numero tra " << min << " e " << max << ": ";
        cin >> n;
    } while (n < min || n > max);
}
```

### 5.5 Gli argomenti devono essere variabili

Un parametro `int &` deve essere collegato a una variabile reale. Non si può passare una costante o un'espressione:

```cpp
raddoppia(a);      // OK
raddoppia(5);      // ERRORE di compilazione: 5 non è una variabile
raddoppia(a + 1);  // ERRORE: a + 1 non è una variabile
```

### 5.6 Riferimento costante: const &

A volte si vuole evitare la copia (perché il dato è grande) ma **senza** permettere alla funzione di modificarlo. Si usa il **riferimento costante** `const tipo &`.

```cpp
void stampaNome(const string &nome) {
    cout << "Ciao, " << nome << endl;
    // nome = "Pippo";   // ERRORE: nome è const
}
```

- Nessuna copia: la funzione lavora sull'originale, quindi è efficiente.
- Nessun rischio: il compilatore impedisce le modifiche.
- Si possono passare anche costanti ed espressioni: `stampaNome("Anna")` funziona.

Regola pratica: per i tipi semplici (`int`, `double`, `char`, `bool`) in sola lettura si usa il passaggio per valore; per `string`, `struct` e `vector` in sola lettura si usa `const &`.

### 5.7 Casi d'uso tipici del passaggio per riferimento

- La funzione deve **modificare** una variabile del chiamante: `scambia`, `azzera`, `incrementa`, `ordinaTre(a, b, c)`.
- La funzione deve **restituire più valori**: `dividi`, `convertiTempo`, `minMax`, `equazioneSecondoGrado` (con le due soluzioni).
- Funzioni di **input** che leggono e riempiono variabili del chiamante: `leggiDati(nome, eta)`.
- Passare dati grandi **senza copiarli**, con `const &` se non vanno modificati.

```cpp
// Ordina tre numeri in modo crescente usando scambia
void ordinaTre(int &a, int &b, int &c) {
    if (a > b) scambia(a, b);
    if (b > c) scambia(b, c);
    if (a > b) scambia(a, b);
}
```

## 6. Cenno: passaggio tramite puntatore

Il passaggio per riferimento con `&` esiste solo in C++. Nel linguaggio C, e in molto codice che incontrerete, lo stesso effetto si ottiene passando l'**indirizzo** della variabile tramite un **puntatore**. Il puntatore è passato per valore, ma attraverso la copia dell'indirizzo la funzione raggiunge la variabile originale.

```cpp
void raddoppia(int *p) {   // p contiene un indirizzo
    *p = *p * 2;            // *p = "la variabile puntata da p"
}

int main() {
    int a = 5;
    raddoppia(&a);          // &a = "indirizzo di a"
    cout << a << endl;      // 10
    return 0;
}
```

|  | Per riferimento | Tramite puntatore |
| --- | --- | --- |
| Intestazione | `void f(int &x)` | `void f(int *p)` |
| Chiamata | `f(a)` | `f(&a)` |
| Uso nel corpo | `x = 10;` | `*p = 10;` |
| Linguaggio | Solo C++ | C e C++ |

Attenzione a non confondere i due significati del simbolo `&`: nell'**intestazione** di una funzione (`int &x`) dichiara un riferimento; **davanti a una variabile** in un'espressione (`&a`) significa «indirizzo di». I puntatori si studiano a fondo più avanti: qui servono soprattutto per capire come vengono passati gli array.

### 6.1 Parametri in, out e in-out: come si realizzano in C e in C++

Ogni parametro ha un **ruolo**, che dipende dalla direzione in cui viaggiano i dati tra chiamante e funzione. Si distinguono tre ruoli.

| Ruolo | Che cosa fa la funzione | Il valore iniziale conta? | Il chiamante vede la modifica? | Esempio |
| --- | --- | --- | --- | --- |
| **in** (ingresso) | Legge il dato e non lo modifica | Sì | No | `dividendo` e `divisore` in `dividi` |
| **out** (uscita) | Scrive un risultato senza leggere il valore di partenza | No | Sì | `quoziente` e `resto` in `dividi` |
| **in-out** (ingresso e uscita) | Legge il valore iniziale e lo modifica | Sì | Sì | `a` e `b` in `scambia`, `n` in `aggiungi(v, n, x)` |

C e C++ **non hanno parole chiave** per dichiarare il ruolo di un parametro. Altri linguaggi le hanno: Ada usa `in`, `out` e `in out`, C# usa `in`, `out` e `ref`. In C e in C++ il ruolo si ottiene scegliendo il **tipo di passaggio**, aggiungendo `const` quando il dato è solo da leggere e, per chiarezza, scrivendolo in un commento.

*Diagram: In entra, out esce, in-out entra ed esce (parametri in, out e in-out · direzione dei dati e sintassi in C e C++)*

**In C** esiste **solo il passaggio per valore**: la funzione riceve sempre una copia. Per i parametri out e in-out si passa allora per valore l'**indirizzo** della variabile, cioè un **puntatore**. La funzione usa `*p` per leggere e scrivere la variabile originale, e il chiamante deve scrivere `&` davanti all'argomento.

```c
#include <stdio.h>

/* in: dividendo, divisore   out: quoziente, resto */
void dividi(int dividendo, int divisore, int *quoziente, int *resto) {
    *quoziente = dividendo / divisore;
    *resto = dividendo % divisore;
}

/* in-out: a, b */
void scambia(int *a, int *b) {
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void) {
    int q, r, x = 3, y = 8;
    dividi(17, 5, &q, &r);      /* & obbligatoria per out */
    scambia(&x, &y);            /* & obbligatoria per in-out */
    printf("%d %d %d %d\n", q, r, x, y);   /* 3 2 8 3 */
    return 0;
}
```

È lo stesso motivo per cui in C si scrive `scanf("%d", &n);`: `n` è un parametro **out** di `scanf`, che deve scriverci il numero letto, quindi le si passa il suo indirizzo. In C, per un parametro in di tipo grande come una `struct`, si usa `const` con il puntatore (`const struct Studente *s`) per evitare la copia senza permettere modifiche.

**In C++** si possono usare gli stessi puntatori, ma di solito si usano i **riferimenti** `&`. Con i riferimenti la chiamata non cambia e nel corpo non servono gli asterischi.

```cpp
// in: dividendo, divisore   out: quoziente, resto
void dividi(int dividendo, int divisore, int &quoziente, int &resto) {
    quoziente = dividendo / divisore;
    resto = dividendo % divisore;
}

// in-out: a, b
void scambia(int &a, int &b) {
    int t = a;
    a = b;
    b = t;
}

int main() {
    int q, r, x = 3, y = 8;
    dividi(17, 5, q, r);        // nessuna & nella chiamata
    scambia(x, y);
    cout << q << " " << r << " " << x << " " << y << endl;   // 3 2 8 3
    return 0;
}
```

In C++ `cin >> n;` non richiede `&` proprio perché `cin` riceve `n` per riferimento.

**Riepilogo.**

| Ruolo | In C | In C++ |
| --- | --- | --- |
| in, tipo semplice | `int x` | `int x` |
| in, tipo grande | `const struct S *p` | `const S &x`, `const string &s` |
| in, array | `const int v[], int n` | `const int v[], int n` |
| out | `int *p` (chiamata `f(&a)`) | `int &x` (chiamata `f(a)`) |
| in-out | `int *p` (chiamata `f(&a)`) | `int &x` (chiamata `f(a)`) |
| out o in-out, array | `int v[], int n` | `int v[], int n` |
| un solo valore out | valore di ritorno, `return` | valore di ritorno, `return` |

Due consigli pratici. Quando il risultato è uno solo, è meglio restituirlo con `return` invece di usare un parametro out. E i parametri in vanno sempre protetti con `const` quando non sono passati per valore: il compilatore impedirà modifiche accidentali.

## 7. Array e funzioni

Gli array «classici» del C++ (`int v[10];`) **non vengono mai copiati** quando si passano a una funzione. Al loro posto viene passato l'**indirizzo del primo elemento**. Il risultato pratico è che un array si comporta sempre **come se fosse passato per riferimento**: se la funzione modifica gli elementi, le modifiche si vedono nel chiamante, senza bisogno di scrivere `&`.

### 7.1 Sintassi

```cpp
void f(int v[], int n);     // forma consigliata: le [] dicono "è un array"
void f(int v[10], int n);   // equivalente: il 10 viene ignorato
void f(int *v, int n);      // equivalente: v è un puntatore al primo elemento
```

Nella chiamata si scrive **solo il nome** dell'array, senza parentesi quadre:

```cpp
int voti[5] = {6, 7, 8, 5, 9};
f(voti, 5);       // corretto
// f(voti[], 5);  // ERRORE di sintassi
// f(voti[5], 5); // ERRORE: voti[5] è un singolo int (e per di più fuori dall'array)
```

### 7.2 La dimensione va passata a parte

La funzione riceve solo l'indirizzo di partenza, quindi **non sa quanti elementi ha l'array**. Per questo si passa quasi sempre un secondo parametro con il numero di elementi da usare. Dentro la funzione `sizeof(v)` restituisce la dimensione di un puntatore (per esempio 8 byte), non quella dell'array: non usatelo per calcolare la lunghezza.

### 7.3 Dimostrazione: la modifica si vede nel chiamante

```cpp
#include <iostream>
using namespace std;

void azzera(int v[], int n) {
    for (int i = 0; i < n; i++)
        v[i] = 0;
}

int main() {
    int a[4] = {3, 7, 1, 9};
    azzera(a, 4);
    for (int i = 0; i < 4; i++)
        cout << a[i] << " ";    // 0 0 0 0
    return 0;
}
```

Confronto con una variabile singola: `void azzeraUno(int x) { x = 0; }` non modifica nulla nel chiamante, mentre `azzera` modifica l'array originale. La differenza non dipende dalla funzione, ma dal fatto che per l'array viene passato l'indirizzo.

*Diagram: Un array passa il suo indirizzo: la funzione modifica le celle originali (array passato a una funzione · indirizzo e dimensione)*

Dell'array viene copiato solo l'indirizzo del primo elemento: attraverso `v` la funzione raggiunge le celle originali di `a`. La dimensione `n` invece è un normale `int` passato per valore.

### 7.4 Proteggere l'array con const

Quando una funzione deve solo **leggere** l'array (stampa, somma, ricerca), si dichiara il parametro `const`. Il compilatore segnala errore se la funzione prova a modificare un elemento, e chi legge l'intestazione capisce subito che l'array non verrà toccato.

```cpp
void stampa(const int v[], int n) {
    for (int i = 0; i < n; i++)
        cout << v[i] << " ";
    cout << endl;
    // v[0] = 100;   // ERRORE: v è const
}
```

| Intestazione | Che cosa fa la funzione con l'array |
| --- | --- |
| `void f(int v[], int n)` | Può leggere e modificare gli elementi (input, ordinamento, azzeramento) |
| `void f(const int v[], int n)` | Può solo leggere gli elementi (stampa, somma, ricerca, massimo) |

### 7.5 Libreria di funzioni sui vettori

Questi sono gli algoritmi di base che ogni studente deve saper scrivere come funzioni.

```cpp
#include <iostream>
using namespace std;

const int MAX = 100;

// INPUT: l'array viene riempito, quindi NON è const
void leggi(int v[], int n) {
    for (int i = 0; i < n; i++) {
        cout << "Elemento " << i << ": ";
        cin >> v[i];
    }
}

// OUTPUT: sola lettura -> const
void stampa(const int v[], int n) {
    for (int i = 0; i < n; i++)
        cout << v[i] << " ";
    cout << endl;
}

// Somma degli elementi
int somma(const int v[], int n) {
    int s = 0;
    for (int i = 0; i < n; i++)
        s += v[i];
    return s;
}

// Media (attenzione alla divisione intera!)
double media(const int v[], int n) {
    if (n == 0) return 0;
    return (double) somma(v, n) / n;
}

// Posizione (indice) del massimo
int posMassimo(const int v[], int n) {
    int pos = 0;
    for (int i = 1; i < n; i++)
        if (v[i] > v[pos])
            pos = i;
    return pos;
}

// Ricerca sequenziale: restituisce l'indice o -1 se non trovato
int cerca(const int v[], int n, int x) {
    for (int i = 0; i < n; i++)
        if (v[i] == x)
            return i;
    return -1;
}

// Conta quante volte compare x
int conta(const int v[], int n, int x) {
    int c = 0;
    for (int i = 0; i < n; i++)
        if (v[i] == x) c++;
    return c;
}

int main() {
    int v[MAX];
    int n;
    cout << "Quanti numeri (max " << MAX << ")? ";
    cin >> n;
    leggi(v, n);
    stampa(v, n);
    cout << "Somma: " << somma(v, n) << endl;
    cout << "Media: " << media(v, n) << endl;
    int p = posMassimo(v, n);
    cout << "Massimo: " << v[p] << " in posizione " << p << endl;
    return 0;
}
```

### 7.6 Combinare array e riferimento: il riempimento parziale

Spesso l'array viene dichiarato grande (`MAX`) ma si usano solo i primi `n` elementi. Se è la funzione di input a decidere quanti sono (per esempio leggendo finché l'utente non inserisce 0), allora `n` deve essere passato **per riferimento**: è un risultato da comunicare al chiamante.

```cpp
// Legge numeri finché l'utente non scrive 0 (o l'array è pieno)
// v: array (modificato tramite indirizzo)
// n: per riferimento, al termine contiene quanti numeri sono stati letti
void leggiFinoAZero(int v[], int &n) {
    n = 0;
    int x;
    cout << "Numero (0 per finire): ";
    cin >> x;
    while (x != 0 && n < MAX) {
        v[n] = x;
        n++;
        cout << "Numero (0 per finire): ";
        cin >> x;
    }
}

// Aggiunge un elemento in coda: n cresce di 1
bool aggiungi(int v[], int &n, int x) {
    if (n >= MAX) return false;   // array pieno
    v[n] = x;
    n++;
    return true;
}

// Elimina l'elemento in posizione pos spostando indietro i successivi
void elimina(int v[], int &n, int pos) {
    for (int i = pos; i < n - 1; i++)
        v[i] = v[i + 1];
    n--;
}
```

Qui si vedono insieme i due meccanismi: l'array `v` è modificato perché viene passato il suo indirizzo, l'intero `n` è modificato perché è passato con `&`. Se `n` fosse passato per valore, il main continuerebbe ad avere il vecchio numero di elementi.

### 7.7 Più risultati da un array

```cpp
// Calcola minimo e massimo in una sola scansione
void minMax(const int v[], int n, int &min, int &max) {
    min = v[0];
    max = v[0];
    for (int i = 1; i < n; i++) {
        if (v[i] < min) min = v[i];
        if (v[i] > max) max = v[i];
    }
}

// nel main:
int mi, ma;
minMax(v, n, mi, ma);
```

L'array è in sola lettura (`const`), i due risultati escono tramite riferimento.

### 7.8 Passare un singolo elemento

Un elemento `v[i]` è una normale variabile del suo tipo. Può essere passato per valore o per riferimento, come qualsiasi `int`. Questo permette di riusare la funzione `scambia` vista nel capitolo 5 per ordinare un array.

```cpp
void scambia(int &a, int &b) {
    int t = a; a = b; b = t;
}

// Ordinamento a bolle (bubble sort) crescente
void ordina(int v[], int n) {
    for (int i = 0; i < n - 1; i++)
        for (int j = 0; j < n - 1 - i; j++)
            if (v[j] > v[j + 1])
                scambia(v[j], v[j + 1]);   // passati per riferimento
}

// Esempio con un elemento passato per valore
bool isPari(int x) { return x % 2 == 0; }

int contaPari(const int v[], int n) {
    int c = 0;
    for (int i = 0; i < n; i++)
        if (isPari(v[i])) c++;          // v[i] passato per valore
    return c;
}
```

### 7.9 Una funzione non può restituire un array

In C++ non si può scrivere `int[] f()`. Non bisogna nemmeno restituire l'indirizzo di un array **locale**: quando la funzione termina l'array viene distrutto e l'indirizzo punta a memoria non più valida. La soluzione corretta è che il **chiamante** dichiari l'array e lo passi alla funzione, che lo riempie.

```cpp
// SBAGLIATO
int* creaVettore() {
    int v[5] = {1, 2, 3, 4, 5};
    return v;          // v viene distrutto al return!
}

// CORRETTO: l'array lo fornisce il chiamante
void copia(const int sorgente[], int destinazione[], int n) {
    for (int i = 0; i < n; i++)
        destinazione[i] = sorgente[i];
}
```

### 7.10 Matrici (array bidimensionali)

Anche le matrici vengono passate tramite indirizzo. Per calcolare la posizione di `m[i][j]` il compilatore deve però conoscere la lunghezza di ogni riga, quindi **il numero di colonne va indicato obbligatoriamente** nell'intestazione (e deve essere una costante). Il numero di righe si può omettere.

```cpp
const int R = 3;
const int C = 4;

void leggiMatrice(int m[][C], int righe) {
    for (int i = 0; i < righe; i++)
        for (int j = 0; j < C; j++)
            cin >> m[i][j];
}

void stampaMatrice(const int m[][C], int righe) {
    for (int i = 0; i < righe; i++) {
        for (int j = 0; j < C; j++)
            cout << m[i][j] << "\t";
        cout << endl;
    }
}

// Somma degli elementi di una riga
int sommaRiga(const int m[][C], int riga) {
    int s = 0;
    for (int j = 0; j < C; j++)
        s += m[riga][j];
    return s;
}

int main() {
    int mat[R][C];
    leggiMatrice(mat, R);
    stampaMatrice(mat, R);
    cout << "Somma riga 0: " << sommaRiga(mat, 0) << endl;
    return 0;
}
```

`void f(int m[][], int r)` è un errore di compilazione: le colonne mancano.

### 7.11 Stringhe in stile C

Un array di `char` terminato da `'\0'` si passa come qualsiasi array, ma non serve la dimensione: la fine si riconosce dal carattere terminatore.

```cpp
int lunghezza(const char s[]) {
    int i = 0;
    while (s[i] != '\0') i++;
    return i;
}

void maiuscolo(char s[]) {
    for (int i = 0; s[i] != '\0'; i++)
        if (s[i] >= 'a' && s[i] <= 'z')
            s[i] = s[i] - 'a' + 'A';
}
```

## 8. E se volessi passare un array per valore?

Con gli array classici non si può: viene sempre passato l'indirizzo. Il C++ moderno offre però due contenitori che si comportano come variabili normali e che quindi si possono passare **sia per valore sia per riferimento**: `std::array` (dimensione fissa) e `std::vector` (dimensione variabile). Per loro valgono esattamente le regole dei capitoli 4 e 5.

### 8.1 Copiare un array classico: la visita di tutte le celle

Un array classico **non si può copiare con un’assegnazione**:

```cpp
int a[5] = {1, 2, 3, 4, 5};
int b[5];
b = a;      // ERRORE di compilazione: gli array non si assegnano
```

L’unico modo è una **visita esaustiva**: un ciclo che passa per tutte le celle, dalla 0 alla n−1, e copia un elemento alla volta.

```cpp
void copia(const int sorgente[], int destinazione[], int n) {
    for (int i = 0; i < n; i++)
        destinazione[i] = sorgente[i];
}
```

Per ottenere lo stesso effetto del passaggio per valore, si fa la copia **prima** della chiamata e si passa alla funzione la copia. La funzione può modificarla come vuole, e l’originale resta intatto.

```cpp
int main() {
    int voti[5] = {7, 4, 9, 6, 8};
    int copiaVoti[5];

    copia(voti, copiaVoti, 5);   // 1. visita di tutte le celle
    ordina(copiaVoti, 5);        // 2. la funzione lavora sulla copia (paragrafo 7.8)

    // voti      = 7 4 9 6 8   originale intatto
    // copiaVoti = 4 6 7 8 9
    return 0;
}
```

*Diagram: Copiare un array classico richiede di visitare tutte le n celle (copia di un array classico · visita di tutte le celle)*

La copia può farla anche la funzione stessa, su un array locale. È quello che fa il passaggio per valore con le variabili singole: la funzione lavora su una copia sua.

```cpp
// Mediana: il valore centrale dopo l'ordinamento.
// Per non disordinare l'array del chiamante, la funzione ordina una sua copia.
double mediana(const int v[], int n) {
    int t[MAX];
    copia(v, t, n);     // copia locale: visita di tutte le n celle
    ordina(t, n);       // modifica solo t
    if (n % 2 == 1)
        return t[n / 2];
    return (t[n / 2 - 1] + t[n / 2]) / 2.0;
}
```

Copiare un array costa **n assegnazioni**: per un array di 1000 elementi sono 1000 copie a ogni chiamata. È il motivo per cui C e C++ non copiano mai gli array automaticamente, ma passano solo l’indirizzo. Le funzioni di libreria `std::copy(a, a + n, b)` (da `<algorithm>`) e `memcpy(b, a, n * sizeof(int))` (da `<cstring>`) evitano di scrivere il ciclo, ma dietro le quinte visitano comunque tutte le celle. Lo stesso vale per `std::array` e `vector`, che si copiano con un semplice `=` o passandoli per valore, come mostrano i prossimi paragrafi.

### 8.2 std::array

```cpp
#include <iostream>
#include <array>
using namespace std;

void perValore(array<int, 5> a) {        // copia di tutti e 5 gli elementi
    a[0] = 100;
}

void perRiferimento(array<int, 5> &a) {  // nessuna copia, lavora sull'originale
    a[0] = 100;
}

int main() {
    array<int, 5> v = {1, 2, 3, 4, 5};
    perValore(v);
    cout << v[0] << endl;   // 1   (modificata solo la copia)
    perRiferimento(v);
    cout << v[0] << endl;   // 100
    return 0;
}
```

Con `std::array` la dimensione fa parte del tipo e si ottiene con `a.size()`: non serve passarla a parte.

### 8.3 std::vector

```cpp
#include <iostream>
#include <vector>
using namespace std;

// Sola lettura: const & (niente copia, niente modifiche)
double media(const vector<int> &v) {
    if (v.empty()) return 0;
    int s = 0;
    for (int x : v) s += x;
    return (double) s / v.size();
}

// Modifica: & (il vettore del chiamante cresce)
void leggi(vector<int> &v) {
    int x;
    cout << "Numero (0 per finire): ";
    cin >> x;
    while (x != 0) {
        v.push_back(x);
        cin >> x;
    }
}

// Per valore: la funzione lavora su una copia e la restituisce ordinata,
// l'originale resta com'era
vector<int> ordinato(vector<int> v) {
    for (size_t i = 0; i + 1 < v.size(); i++)
        for (size_t j = 0; j + 1 < v.size() - i; j++)
            if (v[j] > v[j + 1]) swap(v[j], v[j + 1]);
    return v;
}

int main() {
    vector<int> numeri;
    leggi(numeri);
    vector<int> copiaOrdinata = ordinato(numeri);
    cout << "Media: " << media(numeri) << endl;
    return 0;
}
```

A differenza degli array classici, un `vector` **può** essere restituito con `return`. Il passaggio per valore va usato solo quando serve davvero una copia: con vettori grandi copiare costa tempo e memoria, quindi in sola lettura si preferisce `const vector<int> &`.

### 8.4 Confronto

|  | Array classico `int v[N]` | `std::array<int, N>` | `std::vector<int>` |
| --- | --- | --- | --- |
| Passaggio predefinito | Indirizzo (modificabile) | Per valore (copia) | Per valore (copia) |
| Si può passare per valore? | No | Sì | Sì |
| Per riferimento | Automatico | Con `&` | Con `&` |
| Sola lettura | `const int v[]` | `const array<int,N> &` | `const vector<int> &` |
| Dimensione da passare? | Sì | No (`size()`) | No (`size()`) |
| Si può restituire con return? | No | Sì | Sì |

## 9. Riepilogo: quale passaggio scegliere

La scelta dipende da due domande: **la funzione deve modificare il dato del chiamante?** e **il dato è piccolo o grande?**

| Che cosa devo passare | La funzione lo modifica? | Come scrivo il parametro | Esempio |
| --- | --- | --- | --- |
| Variabile semplice (`int`, `double`, `char`, `bool`) | No | Per valore: `int x` | `bool isPrimo(int n)` |
| Variabile semplice | Sì, o deve restituire più risultati | Per riferimento: `int &x` | `void scambia(int &a, int &b)` |
| `string`, `struct`, `vector` | No | Riferimento costante: `const string &s` | `void stampa(const string &nome)` |
| `string`, `struct`, `vector` | Sì | Per riferimento: `string &s` | `void leggi(vector<int> &v)` |
| Array classico | No | `const int v[], int n` | `int somma(const int v[], int n)` |
| Array classico | Sì | `int v[], int n` | `void ordina(int v[], int n)` |
| Numero di elementi di un array che la funzione cambia | Sì | `int v[], int &n` | `bool aggiungi(int v[], int &n, int x)` |
| Matrice | No / Sì | `(const) int m[][C], int righe` | `void stampaMatrice(const int m[][C], int r)` |

### Le regole da ricordare

1. Per valore = **copia**: le modifiche restano dentro la funzione.
2. Per riferimento (`&`) = **stessa variabile**: le modifiche arrivano al chiamante.
3. Con `return` si restituisce **un solo** valore; per restituirne di più si usano parametri per riferimento.
4. Gli array classici passano **sempre l'indirizzo**: la funzione può modificarli anche senza `&`.
5. Un array in sola lettura si protegge con **`const`**.
6. La **dimensione** di un array classico si passa come parametro separato.
7. Nelle matrici il **numero di colonne** va sempre scritto nell'intestazione.
8. A un parametro per riferimento non costante si può passare solo una **variabile**, mai una costante o un'espressione.

## 10. Parametri di default e overloading

### 10.1 Parametri con valore predefinito

A un parametro si può assegnare un valore predefinito, usato quando nella chiamata l'argomento viene omesso. I parametri con default devono stare **in fondo** alla lista, e il default si scrive una sola volta (di solito nel prototipo).

```cpp
void stampaLinea(int n = 30, char c = '-');   // prototipo con default

int main() {
    stampaLinea();          // 30 trattini
    stampaLinea(10);        // 10 trattini
    stampaLinea(10, '*');   // 10 asterischi
    return 0;
}

void stampaLinea(int n, char c) {
    for (int i = 0; i < n; i++) cout << c;
    cout << endl;
}
```

### 10.2 Overloading (sovraccarico)

In C++ si possono definire più funzioni con **lo stesso nome**, purché abbiano una lista di parametri diversa (per numero o per tipo). Il compilatore sceglie quale chiamare in base agli argomenti. Il solo tipo di ritorno non basta a distinguerle.

```cpp
int massimo(int a, int b)           { return (a > b) ? a : b; }
double massimo(double a, double b)  { return (a > b) ? a : b; }
int massimo(int a, int b, int c)    { return massimo(massimo(a, b), c); }
int massimo(const int v[], int n) {
    int m = v[0];
    for (int i = 1; i < n; i++) if (v[i] > m) m = v[i];
    return m;
}

// massimo(3, 7)        -> versione int, int
// massimo(2.5, 1.2)    -> versione double, double
// massimo(4, 9, 1)     -> versione a tre parametri
// massimo(voti, 5)     -> versione per array
```

## 11. Funzioni inline e funzioni ordinarie

Una funzione **ordinaria** esiste una sola volta nel programma eseguibile e viene **chiamata** a ogni uso. Per una funzione **inline**, invece, il compilatore può **copiare il corpo** al posto di ogni chiamata, così la chiamata scompare. La differenza non sta in cosa calcola la funzione, ma in come il compilatore la traduce.

### 11.1 Come si dichiara

Basta anteporre la parola chiave `inline` alla definizione:

```cpp
inline int quadrato(int x) {
    return x * x;
}

int main() {
    int a = quadrato(3);
    int b = quadrato(5);
    cout << a << " " << b << endl;   // 9 25
    return 0;
}
```

Per chi scrive e chi legge il programma non cambia nulla: la chiamata si scrive allo stesso modo e le regole su parametri per valore e per riferimento restano identiche.

### 11.2 Funzione ordinaria: chiamata a runtime

Il compilatore traduce il corpo della funzione **una sola volta**. Al posto di ogni chiamata mette le istruzioni che, durante l'esecuzione, fanno questi passi:

1. preparano gli argomenti (copia del valore o indirizzo, secondo il tipo di passaggio);
2. salvano l'indirizzo di ritorno, cioè il punto del chiamante da cui riprendere;
3. saltano al codice della funzione;
4. creano sullo stack il record di attivazione con parametri e variabili locali;
5. eseguono il corpo;
6. liberano il record di attivazione e tornano al chiamante con il risultato.

Questi passi aggiuntivi sono il **costo della chiamata** (*overhead*): per una funzione lunga sono trascurabili, per una funzione di una riga come `quadrato` possono richiedere più tempo del calcolo stesso.

### 11.3 Funzione inline: sostituzione in compilazione

Se accetta la richiesta, il compilatore **sostituisce ogni chiamata con il corpo della funzione**, adattato agli argomenti. Nell'esempio, `a = quadrato(3)` diventa in pratica `a = 3 * 3`. Durante l'esecuzione non c'è nessun salto, nessun indirizzo di ritorno e nessun record di attivazione per `quadrato`. Con l'ottimizzazione attiva, il compilatore può anche calcolare subito 9 e 25.

`inline` è una **richiesta**, non un ordine: il compilatore può ignorarla, per esempio se la funzione è lunga o ricorsiva. Può anche fare il contrario: con le ottimizzazioni attive (come `g++ -O2`) i compilatori moderni rendono inline da soli le funzioni brevi, anche senza la parola chiave.

### 11.4 Chi le gestisce

|  | Funzione ordinaria | Funzione inline |
| --- | --- | --- |
| Chi decide come tradurla | Il compilatore: traduce il corpo una volta e genera le istruzioni di chiamata | Il compilatore: decide se accettare `inline` e, se sì, copia il corpo a ogni chiamata |
| Quando avviene la chiamata | A **runtime** (esecuzione): la CPU salta alla funzione e poi torna indietro | Non avviene: la sostituzione è fatta in **compilazione** |
| Chi gestisce parametri e variabili locali | Lo **stack**, con un record di attivazione creato a ogni chiamata e liberato al ritorno | Le variabili diventano parte del codice del chiamante (registri o record di attivazione del chiamante) |
| Ruolo del programmatore | Definisce la funzione | Suggerisce `inline`; l'ultima parola spetta al compilatore |

### 11.5 Quanta memoria occupano

La memoria va guardata da due lati: lo spazio del **codice** nell'eseguibile e lo spazio sullo **stack** durante l'esecuzione. Supponiamo che il corpo tradotto occupi *B* byte e che la funzione venga usata in *N* punti del programma.

|  | Funzione ordinaria | Funzione inline (se il compilatore la espande) |
| --- | --- | --- |
| Codice della funzione | 1 copia: *B* byte, qualunque sia *N* | *N* copie: circa *N* × *B* byte |
| Codice nei punti di chiamata | Poche istruzioni di chiamata per ognuno degli *N* punti | Nessuna istruzione di chiamata |
| Stack durante l'esecuzione | Un record di attivazione (parametri, locali, indirizzo di ritorno) per ogni chiamata in corso, liberato al ritorno | Nessun record proprio: si usa lo spazio del chiamante |
| Tempo di esecuzione | Costo della chiamata a ogni uso | Nessun costo di chiamata |
| Dimensione dell'eseguibile | Più piccola | Cresce con *N* e con la lunghezza del corpo |

In sintesi: inline **scambia spazio con tempo**. Per una funzione di una riga la copia è spesso più piccola delle istruzioni di chiamata stesse, quindi si guadagna su tutti e due i fronti. Per una funzione lunga usata in molti punti, l'eseguibile si gonfia (*code bloat*) e il guadagno di velocità è minimo.

### 11.6 Schema: il main prima e dopo la compilazione

*Diagram: Ordinaria: una copia, tante chiamate. Inline: tante copie, nessuna chiamata (funzione ordinaria e inline · main prima e dopo la compilazione)*

Nel caso A l'eseguibile contiene `quadrato` una volta sola e il `main` la chiama due volte, durante l'esecuzione. Nel caso B le chiamate spariscono: il compilatore scrive direttamente il calcolo nel `main`, una volta per ogni uso. Le istruzioni dell'eseguibile sono scritte in pseudocodice: il vero codice macchina dipende dal processore e dal compilatore.

### 11.7 Quando usarle

- **Sì:** funzioni di poche righe chiamate molto spesso, magari dentro un ciclo: `quadrato`, `massimo`, `isPari`, `valoreAssoluto`.
- **No:** funzioni lunghe, funzioni con cicli complessi, funzioni ricorsive (il corpo non si può copiare all'infinito).
- La parola `inline` serve anche quando una funzione è **definita in un file header** incluso in più file `.cpp`: senza `inline` il linker segnalerebbe definizioni multiple. Le funzioni definite dentro una `class` sono automaticamente inline.

### 11.8 Inline non è una macro #define

Anche una macro del preprocessore copia del testo al posto della chiamata, ma lo fa **senza capire il C++**: non controlla i tipi e non calcola gli argomenti prima di sostituirli.

```cpp
#define QUAD(x) x * x

inline int quadrato(int x) { return x * x; }

int main() {
    cout << QUAD(2 + 3) << endl;      // 11 !  diventa 2 + 3 * 2 + 3
    cout << quadrato(2 + 3) << endl;  // 25    x vale 5, poi 5 * 5
    return 0;
}
```

La funzione inline si comporta esattamente come una funzione: prima calcola l'argomento, poi lo usa. Per questo in C++ si preferisce `inline` alle macro.

## 12. Errori comuni

| Errore | Esempio sbagliato | Correzione |
| --- | --- | --- |
| Dimenticare la `&` quando la funzione deve modificare la variabile | `void scambia(int a, int b)` | `void scambia(int &a, int &b)` |
| Chiamare la funzione senza usare il valore restituito | `raddoppia(a);` con `int raddoppia(int n)` | `a = raddoppia(a);` |
| Passare una costante a un parametro per riferimento | `scambia(x, 5);` | Passare due variabili |
| Scrivere le parentesi quadre nella chiamata | `stampa(v[], n);` | `stampa(v, n);` |
| Calcolare la lunghezza dell'array con `sizeof` dentro la funzione | `int n = sizeof(v) / sizeof(v[0]);` | Passare `n` come parametro |
| Omettere le colonne di una matrice | `void f(int m[][], int r)` | `void f(int m[][C], int r)` |
| Restituire l'indirizzo di un array locale | `int* f() { int v[5]; return v; }` | Far dichiarare l'array al chiamante e passarlo |
| Funzione non `void` senza `return` in qualche ramo | `int segno(int x) { if (x > 0) return 1; if (x < 0) return -1; }` | Aggiungere `return 0;` alla fine |
| Divisione intera nel calcolo della media | `return somma / n;` con due `int` | `return (double) somma / n;` |
| Usare una funzione prima di averla dichiarata | Definizione dopo il `main`, senza prototipo | Scrivere il prototipo prima del `main` |
| Rileggere con `cin` un parametro appena ricevuto per valore | `int quadrato(int n) { cin >> n; return n * n; }` | Il valore arriva dal chiamante: non va riletto |
| Passare per riferimento `n` quando la funzione non lo cambia | `int somma(int v[], int &n)` | `int somma(const int v[], int n)` |

## 13. Programma completo: gestione dei voti di una classe

Il programma riunisce tutti i tipi di passaggio visti nella dispensa: legge nomi e voti di una classe, calcola media, voto minimo e massimo, conta i sufficienti, arrotonda i voti al mezzo voto e stampa la classifica.

```cpp
#include <iostream>
#include <string>
using namespace std;

const int MAX = 30;

// ---------- PROTOTIPI ----------
int    leggiIntervallo(string msg, int min, int max);           // per valore
void   leggiVoti(string nomi[], double voti[], int &n);         // array + n per riferimento
void   stampaTabella(const string nomi[], const double voti[], int n);
double media(const double voti[], int n);
void   minMax(const double voti[], int n, int &posMin, int &posMax);
int    contaSufficienti(const double voti[], int n);
void   scambiaVoto(double &a, double &b);
void   scambiaNome(string &a, string &b);
void   ordinaPerVoto(string nomi[], double voti[], int n);
void   arrotonda(double &voto);                                 // singola variabile per riferimento

// ---------- MAIN ----------
int main() {
    string nomi[MAX];
    double voti[MAX];
    int n;

    leggiVoti(nomi, voti, n);
    if (n == 0) {
        cout << "Nessuno studente inserito." << endl;
        return 0;
    }

    cout << "\n--- Elenco inserito ---" << endl;
    stampaTabella(nomi, voti, n);

    int pMin, pMax;
    minMax(voti, n, pMin, pMax);
    cout << "\nMedia della classe: " << media(voti, n) << endl;
    cout << "Voto piu' alto:  " << nomi[pMax] << " (" << voti[pMax] << ")" << endl;
    cout << "Voto piu' basso: " << nomi[pMin] << " (" << voti[pMin] << ")" << endl;
    cout << "Sufficienti: " << contaSufficienti(voti, n) << " su " << n << endl;

    for (int i = 0; i < n; i++)
        arrotonda(voti[i]);                 // ogni elemento passato per riferimento

    ordinaPerVoto(nomi, voti, n);
    cout << "\n--- Classifica (voti arrotondati al mezzo voto) ---" << endl;
    stampaTabella(nomi, voti, n);
    return 0;
}

// ---------- DEFINIZIONI ----------

// Legge un intero compreso tra min e max (parametri per valore)
int leggiIntervallo(string msg, int min, int max) {
    int x;
    do {
        cout << msg;
        cin >> x;
    } while (x < min || x > max);
    return x;
}

// Riempie i due array paralleli; n esce per riferimento
void leggiVoti(string nomi[], double voti[], int &n) {
    n = leggiIntervallo("Quanti studenti (0-30)? ", 0, MAX);
    for (int i = 0; i < n; i++) {
        cout << "Nome studente " << i + 1 << ": ";
        cin >> nomi[i];
        do {
            cout << "Voto di " << nomi[i] << " (1-10): ";
            cin >> voti[i];
        } while (voti[i] < 1 || voti[i] > 10);
    }
}

// Sola lettura: entrambi gli array sono const
void stampaTabella(const string nomi[], const double voti[], int n) {
    for (int i = 0; i < n; i++)
        cout << i + 1 << ". " << nomi[i] << "\t" << voti[i] << endl;
}

double media(const double voti[], int n) {
    double s = 0;
    for (int i = 0; i < n; i++)
        s += voti[i];
    return s / n;
}

// Due risultati -> due parametri per riferimento
void minMax(const double voti[], int n, int &posMin, int &posMax) {
    posMin = 0;
    posMax = 0;
    for (int i = 1; i < n; i++) {
        if (voti[i] < voti[posMin]) posMin = i;
        if (voti[i] > voti[posMax]) posMax = i;
    }
}

int contaSufficienti(const double voti[], int n) {
    int c = 0;
    for (int i = 0; i < n; i++)
        if (voti[i] >= 6) c++;
    return c;
}

void scambiaVoto(double &a, double &b) { double t = a; a = b; b = t; }
void scambiaNome(string &a, string &b) { string t = a; a = b; b = t; }

// Ordina in modo decrescente per voto, spostando anche i nomi
void ordinaPerVoto(string nomi[], double voti[], int n) {
    for (int i = 0; i < n - 1; i++)
        for (int j = 0; j < n - 1 - i; j++)
            if (voti[j] < voti[j + 1]) {
                scambiaVoto(voti[j], voti[j + 1]);
                scambiaNome(nomi[j], nomi[j + 1]);
            }
}

// Arrotonda al mezzo voto piu' vicino: 6.3 -> 6.5, 7.2 -> 7
void arrotonda(double &voto) {
    voto = (int)(voto * 2 + 0.5) / 2.0;
}
```

Esempio di esecuzione con tre studenti (Anna 7.2, Luca 5.4, Sara 8.8): media 7.13, voto più alto Sara, voto più basso Luca, 2 sufficienti su 3. La classifica finale, con i voti arrotondati, è Sara 9, Anna 7, Luca 5.5.

### Dove si trova ogni tipo di passaggio

| Funzione | Parametri | Tipo di passaggio e motivo |
| --- | --- | --- |
| `leggiIntervallo` | `msg`, `min`, `max` | Per valore: dati solo da leggere; il risultato esce con `return` |
| `leggiVoti` | `nomi[]`, `voti[]`, `int &n` | Array modificati tramite indirizzo; `n` per riferimento perché lo decide la funzione |
| `stampaTabella`, `media`, `contaSufficienti` | `const ... []` | Array in sola lettura, protetti con `const` |
| `minMax` | `int &posMin`, `int &posMax` | Due risultati: due parametri di uscita per riferimento |
| `scambiaVoto`, `scambiaNome` | `double &`, `string &` | Per riferimento: devono modificare entrambe le variabili |
| `ordinaPerVoto` | `nomi[]`, `voti[]` | Array modificati; i singoli elementi `voti[j]` passano per riferimento a `scambiaVoto` |
| `arrotonda` | `double &voto` | Variabile singola per riferimento; nel main riceve `voti[i]`, un elemento dell'array |

Nota: `leggiIntervallo` riceve `string msg` per valore per semplicità; in un programma reale si scriverebbe `const string &msg` per evitare la copia.

## 14. Esercizi proposti

### A. Domande di teoria

1. Qual è la differenza tra parametro formale e parametro attuale?
2. A che cosa serve il prototipo di una funzione? Quando è obbligatorio?
3. Spiega con un esempio perché una funzione `scambia` con passaggio per valore non funziona.
4. Perché una funzione che riceve un array può modificarlo anche senza il simbolo `&`?
5. Perché è necessario passare la dimensione di un array come parametro separato?
6. Quando conviene usare `const &` invece del passaggio per valore?
7. Perché nell'intestazione di una funzione che riceve una matrice va indicato il numero di colonne?
8. Come può una funzione «restituire» tre risultati diversi?

### B. Prevedi l'output

Per ogni frammento scrivi che cosa stampa il programma, poi apri la soluzione.

**B1**

```cpp
void f(int a, int &b) {
    a = a + 1;
    b = b + a;
}
// main:
int x = 2, y = 3;
f(x, y);
cout << x << " " << y;
```

- Soluzione B1

  Stampa `2 6`. `a` è una copia di `x` e diventa 3, ma `x` resta 2. `b` è `y`: diventa 3 + 3 = 6.

**B2**

```cpp
void g(int v[], int n) {
    for (int i = 0; i < n; i++)
        v[i] = v[i] * 2;
    n = 0;
}
// main:
int a[3] = {1, 2, 3};
int n = 3;
g(a, n);
for (int i = 0; i < 3; i++) cout << a[i] << " ";
cout << "n=" << n;
```

- Soluzione B2

  Stampa `2 4 6 n=3`. L'array viene modificato perché è passato il suo indirizzo; `n` è passato per valore, quindi l'azzeramento resta dentro `g`.

**B3**

```cpp
int h(int &x) {
    x = x * 2;
    return x + 1;
}
// main:
int a = 4;
int b = h(a);
cout << a << " " << b;
```

- Soluzione B3

  Stampa `8 9`. `a` viene raddoppiata tramite il riferimento; il valore restituito è 8 + 1.

**B4**

```cpp
void m(int &a, int &b) {
    a = a + 1;
    b = b + 1;
}
// main:
int x = 5;
m(x, x);
cout << x;
```

- Soluzione B4

  Stampa `7`. `a` e `b` sono entrambi riferimenti alla stessa variabile `x`, che viene incrementata due volte.

### C. Esercizi di programmazione

**Livello base (variabili singole)**

1. Scrivi `int potenza(int base, int esp)` che calcola la potenza senza usare `pow`.
2. Scrivi `bool isBisestile(int anno)` e usala per contare gli anni bisestili tra due anni inseriti dall'utente.
3. Scrivi `void ordinaDue(int &a, int &b)` che mette in `a` il minore e in `b` il maggiore.
4. Scrivi `void cifre(int n, int &somma, int &quante)` che calcola la somma delle cifre di `n` e quante cifre ha.
5. Scrivi `bool equazione2(double a, double b, double c, double &x1, double &x2)` che risolve un'equazione di secondo grado: restituisce `false` se non ci sono soluzioni reali, altrimenti `true` e le soluzioni in `x1` e `x2`.
6. Scrivi `void frazioneRidotta(int &num, int &den)` che riduce una frazione ai minimi termini usando una funzione `int mcd(int a, int b)`.

**Livello intermedio (array)**

7. Scrivi `void leggiPositivi(int v[], int &n)` che legge numeri finché l'utente non inserisce un numero negativo, e `void stampaInverso(const int v[], int n)`.
8. Scrivi `int contaMaggiori(const int v[], int n, int soglia)`.
9. Scrivi `void inverti(int v[], int n)` che inverte l'array sul posto, usando `scambia`.
10. Scrivi `bool isOrdinato(const int v[], int n)` che verifica se l'array è ordinato in modo crescente.
11. Scrivi `void separaPariDispari(const int v[], int n, int pari[], int &np, int dispari[], int &nd)`.
12. Scrivi `bool inserisci(int v[], int &n, int pos, int x)` che inserisce `x` in posizione `pos` spostando avanti gli elementi successivi.
13. Scrivi `int ricercaBinaria(const int v[], int n, int x)` su un array ordinato.

**Livello avanzato (matrici e progetto)**

14. Con una matrice `int m[N][N]`, scrivi le funzioni `sommaDiagonale`, `trasposta` (sul posto) e `isSimmetrica`.
15. Scrivi `void sommaRigheColonne(const int m[][C], int r, int sommeR[], int sommeC[])`.
16. Estendi il programma del capitolo 13: aggiungi una funzione che cerca uno studente per nome e restituisce la posizione, e una che elimina uno studente aggiornando `n`.
17. Riscrivi gli esercizi 7–10 usando `vector<int>` e scegli per ogni funzione tra passaggio per valore, `&` e `const &`, motivando la scelta in un commento.

### D. Scegli il passaggio giusto

Per ogni funzione descritta scrivi solo l'intestazione, scegliendo il tipo di passaggio corretto.

1. Una funzione che calcola il perimetro di un rettangolo dati base e altezza.
2. Una funzione che azzera tutti gli elementi di un array di `double`.
3. Una funzione che legge da tastiera nome ed età di una persona.
4. Una funzione che stampa una `string` molto lunga.
5. Una funzione che restituisce media, minimo e massimo di un array di interi.
6. Una funzione che aggiunge un elemento in coda a un array parzialmente riempito.

- Soluzioni D
  1. `double perimetro(double base, double altezza)`
  2. `void azzera(double v[], int n)`
  3. `void leggiPersona(string &nome, int &eta)`
  4. `void stampa(const string &s)`
  5. `void statistiche(const int v[], int n, double &media, int &min, int &max)`
  6. `bool aggiungi(int v[], int &n, int x)`
