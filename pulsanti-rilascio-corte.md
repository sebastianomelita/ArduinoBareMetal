>[Torna all'indice](indexpulsanti.md)   >[versione in Python](pulsanti-rilascio-corte-mpy.md)

# Pulsanti: versioni corte non bloccanti, solo azione al rilascio

Queste versioni hanno solo la callback del **rilascio**: `doOnFall()` nel pull-down,
`doOnRise()` nel pull-up. Senza azione alla pressione il codice si accorcia.

> Perché si agisce al rilascio, le eccezioni e quale metodo usare nelle situazioni reali: [debounce-fenomeni.md, sezioni 5 e 6](debounce-fenomeni.md#5-pressione-o-rilascio-quando-agire)
> Le quattro situazioni critiche di un debouncer (rimbalzi alla pressione e al rilascio, buchi, spike) e come si sceglie il tempo di antirimbalzo: [debounce-fenomeni.md](debounce-fenomeni.md)
> Versioni complete, con azione alla pressione e al rilascio: [pulsanti-rilascio.md](pulsanti-rilascio.md)
> Esempi con due task concorrenti, toggle e blink (pull-down): [toggle-blink-pulldown.md](toggle-blink-pulldown.md)
> Tecniche bloccanti (waitUntilInputLow / waitUntilInputHigh), dalla più semplice alla più robusta: [pulsanti-bloccanti.md](pulsanti-bloccanti.md)

Per riconoscere il rilascio bisogna comunque ricordare che prima il pulsante era premuto.
Nella maggior parte delle tecniche questa memoria c'è già, senza variabili booleane in più:

| Tecnica | Dove sta la memoria "era premuto" | Bool in più |
| --- | --- | --- |
| millis() | variabile `pressioneIniziata` | sì |
| DiffTimer | `timerState`, dentro la libreria | no |
| changed() | `val00`, il livello accettato | no |
| Schedulatore | `precval`, il campione precedente | no |

## Le tecniche in breve

Le tecniche di questa dispensa si riducono a **quattro meccanismi**. Le sezioni raggruppate nella prima riga sono lo stesso meccanismo scritto con strumenti diversi: cambia solo chi tiene il tempo (lo sketch con `millis()` o un oggetto di `urutils.h`).

| Sez. | Meccanismo | Pressione | Rilascio | Buco a premuto | Spike a riposo | Nome in letteratura |
| --- | --- | --- | --- | --- | --- | --- |
| [1](#1-versione-non-bloccante-con-millis), [5](#5-versione-non-bloccante-con-difftimer) | Timer che riparte a ogni lettura "premuto": `millis()`, DiffTimer | subito | confermato (50 ms) | filtrato | **non filtrato** | eager-defer (asimmetrica) |
| [2](#2-versione-con-schedulatore-non-bloccante) | Schedulatore | alla lettura (in media 25 ms) | alla lettura | solo se nessuna lettura ci cade dentro | solo se nessuna lettura ci cade dentro | campionamento a tempo base |
| [3](#3-versione-non-bloccante-a-livello-stabile-con-changed) | Livello stabile: `changed()` | confermata (50 ms) | confermato (50 ms) | filtrato | filtrato | defer, *stable interval* |
| [4](#4-senza-conferma-il-primo-cambio-è-creduto-subito) | Lockout | subito | subito | **non filtrato** | **non filtrato** | eager, *lock-out* |

I rimbalzi alla pressione e al rilascio sono filtrati da tutte e quattro. Gli interrupt su entrambi i fronti e le tecniche bloccanti di [pulsanti-bloccanti.md](pulsanti-bloccanti.md) si comportano come la prima riga. I nomi dell'ultima colonna sono quelli usati nel firmware per tastiere QMK (*eager*, *defer*) e nella libreria Bounce2 (*stable interval*, *lock-out*).

## 1. Versione non bloccante con millis()

> **Rileva:** rimbalzi alla pressione e al rilascio, buco a pulsante premuto. **Non rileva:** spike a riposo (pressione e rilascio falsi).
>
> **Prontezza** sulla pressione, riconosciuta alla prima lettura alta. **Sicurezza** sul rilascio, confermato da 50 ms di livello basso: l'azione arriva 50 ms dopo l'ultimo rimbalzo.
>
> **Applicazioni tipiche:** pulsanti di pannelli e menu dove serve una risposta pronta alla pressione, toggle con pulsanti in buono stato e cavi corti: è la scelta di base delle esercitazioni. Nelle tastiere con firmware QMK esiste come modalità asimmetrica: pressione subito, rilascio confermato.

Qui la variabile `pressioneIniziata`, vera dalla prima lettura "premuto" finché non sono passati
50 ms dall'ultima (l'uscita di un timer TOF da 50 ms, nel linguaggio dei PLC), serve: senza, a pulsante rilasciato `millis() - finePressione > 50` resterebbe
vera per sempre e l'azione scatterebbe a ogni giro di `loop()`.

<p align="center">
  <img src="img/debounce-millis-pulldown.gif" alt="Animazione del debounce con millis() (pull-down)" width="900">
</p>

Con il pull-up il comportamento è identico con i livelli invertiti: il pulsante premuto legge LOW, la pressione è un fronte di discesa e il rilascio un fronte di salita.

L'animazione mostra la versione completa della dispensa principale, con `doOnRise()` e il controllo su `pressioneIniziata` alla pressione; qui quella parte manca, ma rimbalzi, disturbo e conferma del rilascio si comportano allo stesso modo.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
unsigned long finePressione = 0;
bool pressioneIniziata = false;

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (digitalRead(P1) == HIGH) {
    pressioneIniziata = true;
    finePressione = millis();
  } else if (pressioneIniziata &&
             millis() - finePressione > 50) {
    pressioneIniziata = false;
    doOnFall();
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
unsigned long finePressione = 0;
bool pressioneIniziata = false;

void doOnRise() {
  // RILASCIO (fronte di salita):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (digitalRead(P1) == LOW) {
    pressioneIniziata = true;
    finePressione = millis();
  } else if (pressioneIniziata &&
             millis() - finePressione > 50) {
    pressioneIniziata = false;
    doOnRise();
  }
}
```

</td>
</tr>
</table>

## 2. Versione con schedulatore non bloccante

> **Rileva:** rimbalzi alla pressione e al rilascio. **Solo in parte:** buco e spike, filtrati solo se nessuna lettura ci cade dentro.
>
> Né prontezza né conferma: pressione e rilascio arrivano alla prima lettura che li vede, in media 25 ms dopo. **Sicurezza** statistica, che migliora chiedendo N letture uguali.
>
> **Applicazioni tipiche:** molti pulsanti o ingressi letti insieme a intervalli fissi, programmi già organizzati a tempo base; i videogiochi su PC e console leggono i tasti allo stesso modo, una volta per fotogramma, ma su segnali già filtrati dal firmware del controller: il confronto con il fotogramma precedente serve solo a trovare i fronti.

Il rilascio viene riconosciuto con un ritardo fino a `TBASE` ms.

<p align="center">
  <img src="img/debounce-schedulatore-pulldown.gif" alt="Animazione del debounce con schedulatore (pull-down)" width="900">
</p>

Con il pull-up il comportamento è identico con i livelli invertiti: il pulsante premuto legge LOW, la pressione è un fronte di discesa e il rilascio un fronte di salita.

L'animazione mostra la versione completa della dispensa principale, che riconosce anche il fronte di salita con `doOnRise()`; qui si controlla solo quello di discesa, il campionamento è lo stesso.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
#define TBASE 50
unsigned long precm = 0;
byte precval = LOW, val;

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (millis() - precm >= TBASE) {
    precm = millis();
    val = digitalRead(P1);
    if (precval == HIGH &&
        val == LOW) {
      doOnFall();
    }
    precval = val;
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
#define TBASE 50
unsigned long precm = 0;
byte precval = HIGH, val;

void doOnRise() {
  // RILASCIO (fronte di salita):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (millis() - precm >= TBASE) {
    precm = millis();
    val = digitalRead(P1);
    if (precval == LOW &&
        val == HIGH) {
      doOnRise();
    }
    precval = val;
  }
}
```

</td>
</tr>
</table>

## 3. Versione non bloccante a livello stabile con changed()

> **Rileva:** tutte e quattro le situazioni: rimbalzi alla pressione e al rilascio, buco a pulsante premuto, spike a riposo.
>
> **Sicurezza** su pressione e rilascio, tutti e due confermati da 50 ms di livello fermo. Nessuna prontezza: ogni evento arriva 50 ms dopo l'ultimo rimbalzo.
>
> **Applicazioni tipiche:** toggle e contatori, start di una macchina, pulsanti su cavi lunghi o vicino a motori, sensori a 24 V che contano pezzi (nei PLC il doppio conteggio si evita con due timer, uno all'attivazione e uno alla disattivazione: è lo stesso principio). Funzionano così anche il filtro dei moduli di ingresso dei PLC e del debounce predefinito (*defer*) delle tastiere con firmware QMK.

Le versioni 1 e 2 accettano la **pressione** alla prima lettura che la vede, senza confermarla.
La 1 conferma solo il **rilascio**. Questa invece accetta un nuovo livello, in **tutte e due** le direzioni, solo quando è
rimasto fermo per più di 50 ms (la macchina a stati di [debouncerFSM.md](debouncerFSM.md)): `val0` è
l'ultima lettura e ogni sua variazione fa ripartire il conteggio, `val00` è il livello accettato.
Il rilascio è il giro in cui `changed()` è vera e `val00` è tornato al livello di riposo.

Così viene filtrato anche uno **spike alto a pulsante rilasciato** (disturbo sui cavi), che le altre
versioni prenderebbero per una pressione. Il prezzo: una pressione più breve di 50 ms viene scartata.

<p align="center">
  <img src="img/debounce-changed-pulldown.gif" alt="Animazione del debounce a livello stabile con changed() (pull-down)" width="900">
</p>

L'animazione mostra la versione completa della dispensa principale, che chiama anche `doOnRise()` quando la pressione viene accettata; qui si usa solo il rilascio, il filtro è lo stesso.

Con il pull-up il comportamento è identico con i livelli invertiti: riposo HIGH, premuto LOW.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
byte val0  = LOW;  // ultima lettura
byte val00 = LOW;  // livello accettato
unsigned long last = 0; // ultima variazione

bool changed() {
  // vero solo quando il pin ha un
  // nuovo livello fermo da più di 50 ms
  byte val = digitalRead(P1);
  if (val != val0) {
    // variazione: rimbalzo, disturbo
    // o fronte vero, si riparte
    val0 = val;
    last = millis();
  } else if (val != val00 &&
             millis() - last > 50) {
    val00 = val;  // livello stabile
    return true;
  }
  return false;
}

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (changed() && val00 == LOW) {
    doOnFall();   // rilascio confermato
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
byte val0  = HIGH;  // ultima lettura
byte val00 = HIGH;  // livello accettato
unsigned long last = 0; // ultima variazione

bool changed() {
  // vero solo quando il pin ha un
  // nuovo livello fermo da più di 50 ms
  byte val = digitalRead(P1);
  if (val != val0) {
    // variazione: rimbalzo, disturbo
    // o fronte vero, si riparte
    val0 = val;
    last = millis();
  } else if (val != val00 &&
             millis() - last > 50) {
    val00 = val;  // livello stabile
    return true;
  }
  return false;
}

void doOnRise() {
  // RILASCIO (fronte di salita):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (changed() && val00 == HIGH) {
    doOnRise();   // rilascio confermato
  }
}
```

</td>
</tr>
</table>

**Perché in `changed()` funzionerebbe anche senza `else`.** L'`else if` dice "se il pin non è appena
cambiato, controlla se è fermo da abbastanza". Ma la stessa informazione è già nel timer: nel giro in
cui il pin cambia, il primo `if` ha appena scritto `last = millis()`, quindi `millis() - last` vale
circa 0 e la condizione `> 50` è falsa comunque. Si potrebbe scrivere anche così:

```cpp
  if (val != val0) {
    val0 = val;
    last = millis();      // il timer riparte
  }
  if (val != val00 &&     // nel giro del cambio:
      millis() - last > 50) {  // vale ~0, falso
    val00 = val;
    return true;
  }
```

Il pin è "rimasto fermo" non perché lo dice l'`else`, ma perché ogni variazione, anche un rimbalzo di
un microsecondo, riporta `last` al momento attuale: `millis() - last > 50` significa proprio "nessuna
variazione negli ultimi 50 ms". L'`else` rende esplicito a chi legge ciò che il timer garantisce già.

**L'`else` che invece serve: nel `loop()`.** `changed()` restituisce `true` **una sola volta** per
fronte e intanto aggiorna `val00`. Per agire su tutti e due i fronti va chiamata **una sola volta** per
giro, e la scelta fra pressione e rilascio si fa guardando `val00`:

```cpp
void loop() {
  if (changed()) {          // una sola chiamata
    if (val00 == HIGH) {
      doOnRise();           // pressione confermata
    } else {
      doOnFall();           // rilascio confermato
    }
  }
}
```

Scrivere `if (changed() && val00 == LOW) ... else if (changed() && val00 == HIGH) ...` è un errore: alla
pressione la prima chiamata restituisce `true` e porta `val00` a HIGH, il primo ramo salta, e la
seconda chiamata trova `val00` già aggiornato e restituisce `false`. `doOnRise()` non verrebbe mai
eseguita.

**La stessa logica è nella libreria.** In `urutils.h` c'è la struct `Debouncer`, con le stesse
variabili `val0`, `val00` e `last` e lo stesso metodo `changed()`: un oggetto per pulsante, creato con
il livello di riposo.

```cpp
#include "urutils.h"
Debouncer deb(LOW);              // pull-down: riposo LOW (con il pull-up: Debouncer deb(HIGH);)

void loop() {
  if (deb.changed(P1, 50)) {     // nuovo livello fermo da più di 50 ms
    if (deb.val00 == LOW) {
      doOnFall();                // rilascio confermato
    }
  }
}
```

## 4. Senza conferma: il primo cambio è creduto subito

> **Rileva:** rimbalzi alla pressione e al rilascio. **Non rileva:** buco a pulsante premuto (rilascio e pressione falsi) e spike a riposo (pressione e rilascio falsi).
>
> **Prontezza** su pressione e rilascio, tutti e due creduti al primo cambio, senza ritardo. Nessuna sicurezza: non c'è conferma.
>
> **Applicazioni tipiche:** giochi su microcontrollore e altri comandi dove conta la prontezza e un errore raro è tollerato. Nelle tastiere con firmware QMK è la modalità *eager*: bassa latenza, ma nessuna resistenza ai disturbi.

Le versioni 1 e 3 confermano il rilascio, la 2 legge solo ogni 50 ms. Questa non conferma **nulla**: è la tecnica
*lockout*. Il pin è letto a ogni giro di `loop()`; un cambio rispetto a `stabile`, il livello accettato,
è creduto **nello stesso giro in cui viene letto**, e per i 50 ms successivi i cambi sono **ignorati**:
i rimbalzi cadono in questa finestra e non vengono visti. Il rilascio è il cambio verso il livello di
riposo.

Non è uno schedulatore: `t0` non si aggiorna a ogni lettura ma **solo quando si accetta un cambio**,
quindi a pulsante fermo la condizione `millis() - t0 > 50` è sempre vera e il pin è letto a ogni giro.

| | Quando si legge il pin | Quando un cambio diventa un evento | Ruolo dei 50 ms |
| --- | --- | --- | --- |
| millis() e DiffTimer (sez. 1 e 5) | a ogni giro | pressione **subito**; rilascio dopo 50 ms senza letture "premuto" | **prima** del rilascio: conferma (la pressione non è confermata) |
| Schedulatore (sez. 2) | una volta ogni 50 ms, sempre | alla prima lettura che lo vede (in media 25 ms dopo) | intervallo fra due letture |
| `changed()` (sez. 3) | a ogni giro | dopo 50 ms di livello fermo, cioè 50 ms dopo l'ultimo rimbalzo | **prima** dell'evento: conferma |
| Lockout (questa sezione) | a ogni giro, tranne nei 50 ms dopo un evento | **subito**, alla prima lettura | **dopo** l'evento: finestra in cui i cambi sono ignorati |

La tecnica più facile da confondere con il lockout è la versione 1: anche lì la pressione è creduta subito. La differenza è nel rilascio: la versione 1 lo **conferma** con 50 ms di livello basso, il lockout lo crede **subito** come la pressione.

<p align="center">
  <img src="img/debounce-confronto-lockout.png" alt="Confronto fra lockout, schedulatore e changed() sullo stesso segnale" width="900">
</p>

La figura mette a confronto le tre tecniche sullo stesso segnale. Il lockout crede subito a ogni cambio e poi si blocca per 50 ms (in grigio): è il più pronto, ma sbaglia sul buco e sullo spike. Lo schedulatore legge una volta ogni 50 ms: riconosce gli eventi veri con un ritardo di 25 ms, e qui evita buco e spike solo perché nessuna lettura ci cade sopra. `changed()` aspetta 50 ms di livello fermo (in azzurro) **prima** di ogni evento: è in ritardo di 50 ms sull'ultimo rimbalzo, ma scarta buco e spike.

<p align="center">
  <img src="img/debounce-lockout-pulldown.gif" alt="Animazione della tecnica lockout: il primo cambio è creduto subito, poi 50 ms di blocco (pull-down)" width="900">
</p>

L'animazione mostra la versione completa della dispensa principale, che chiama anche `doOnRise()`; qui si usa solo il rilascio.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
byte stabile = LOW;      // livello accettato
unsigned long t0 = 0;    // ultimo cambio accettato

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // creduto alla prima lettura LOW.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  byte val = digitalRead(P1);  // letto
                               // a ogni giro
  // un cambio fuori dalla finestra
  // di blocco è creduto SUBITO
  if (val != stabile &&
      millis() - t0 > 50) {
    stabile = val;
    t0 = millis();  // per 50 ms i
                    // cambi sono ignorati
    if (stabile == LOW) {
      doOnFall();      // rilascio
    }
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
byte stabile = HIGH;      // livello accettato
unsigned long t0 = 0;    // ultimo cambio accettato

void doOnRise() {
  // RILASCIO (fronte di salita):
  // creduto alla prima lettura HIGH.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  byte val = digitalRead(P1);  // letto
                               // a ogni giro
  // un cambio fuori dalla finestra
  // di blocco è creduto SUBITO
  if (val != stabile &&
      millis() - t0 > 50) {
    stabile = val;
    t0 = millis();  // per 50 ms i
                    // cambi sono ignorati
    if (stabile == HIGH) {
      doOnRise();      // rilascio
    }
  }
}
```

</td>
</tr>
</table>

**Cosa garantisce.** I rimbalzi, se durano meno di 50 ms (0 errori in simulazione), e la risposta più
pronta possibile: il rilascio è riconosciuto al primo fronte, senza ritardo.

**Cosa non garantisce.** Un **buco** a pulsante premuto è creduto come un rilascio, e uno **spike** a
riposo, seguito 50 ms dopo dal ritorno a riposo, produce un rilascio falso: in simulazione circa 8 errori
su 10 per il buco, e sempre (5000 su 5000) per lo spike.

**La stessa logica è nella libreria.** In `urutils.h` c'è la struct `Lockout`:

```cpp
#include "urutils.h"
Lockout lk(LOW);                 // pull-down: riposo LOW (con il pull-up: Lockout lk(HIGH);)

void loop() {
  if (lk.changed(P1, 50) && lk.stato == LOW) {
    doOnFall();                  // rilascio
  }
}
```

**Dove va bene.** Dove conta la prontezza e un errore raro è accettabile, come nei **videogiochi**. La
spiegazione completa, con il confronto con lo schedulatore e con `changed()`, è nella sezione 4 di
[pulsanti-rilascio.md](pulsanti-rilascio.md); la variante con `delay()` è nella sezione 0 di [pulsanti-bloccanti.md](pulsanti-bloccanti.md).

### Variante del lockout: pressione e rilascio scritti separati

> **Rileva:** rimbalzi alla pressione e al rilascio. **Non rileva:** buco a pulsante premuto (rilascio e pressione falsi) e spike a riposo (pressione e rilascio falsi). Sono le stesse situazioni del lockout: è lo stesso algoritmo, scritto in un altro modo.
>
> **Prontezza** su pressione e rilascio, tutti e due creduti al primo cambio; dopo ogni cambio accettato, 50 ms di blocco.
>
> **Applicazioni tipiche:** le stesse del lockout. È la forma che viene naturale scrivendo il codice da zero, con un ramo per la pressione e uno per il rilascio, e rende più facile mettere azioni diverse sui due fronti.

Anche questo è un **lockout**: ogni cambio è creduto **subito**, alla prima lettura, e per i 50 ms
successivi i cambi sono ignorati. I 50 ms vengono **dopo** l'evento, non prima: non c'è nessuna conferma.

Invece di un solo `if` che confronta la lettura con il livello accettato, si scrivono **due rami**, uno
per fronte. `statoPremuto` è il livello accettato, ma espresso come "premuto sì/no" invece che come HIGH/LOW:
per questo parte da `false` sia nel pull-down sia nel pull-up, e cambiano solo i livelli letti.
`ultimoCambio` è il `t0` del lockout: si aggiorna **in tutti e due i rami**, alla pressione e al rilascio
accettati.

È proprio questo il punto: se si salvasse il tempo solo alla pressione, il controllo dei 50 ms sulla
pressione misurerebbe il tempo dalla pressione precedente, sarebbe sempre vero e un rimbalzo al
rilascio verrebbe contato come una nuova pressione. Salvandolo anche al rilascio, ogni ramo misura il
tempo dal cambio accettato che lo precede: la pressione dal rilascio, il rilascio dalla pressione.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
bool statoPremuto = false;  // livello
                            // accettato
unsigned long ultimoCambio = 0;
                 // ultimo cambio accettato

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // creduto alla prima lettura LOW.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  byte valore = digitalRead(P1);

  if (valore == HIGH && !statoPremuto &&
      millis() - ultimoCambio > 50) {
    // PRESSIONE: creduta subito,
    // poi 50 ms di blocco
    statoPremuto = true;
    ultimoCambio = millis();
  } else if (valore == LOW && statoPremuto &&
             millis() - ultimoCambio > 50) {
    // RILASCIO: creduto subito,
    // poi 50 ms di blocco
    statoPremuto = false;
    ultimoCambio = millis();
    doOnFall();
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
bool statoPremuto = false;  // livello
                            // accettato
unsigned long ultimoCambio = 0;
                 // ultimo cambio accettato

void doOnRise() {
  // RILASCIO (fronte di salita):
  // creduto alla prima lettura HIGH.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  byte valore = digitalRead(P1);

  if (valore == LOW && !statoPremuto &&
      millis() - ultimoCambio > 50) {
    // PRESSIONE: creduta subito,
    // poi 50 ms di blocco
    statoPremuto = true;
    ultimoCambio = millis();
  } else if (valore == HIGH && statoPremuto &&
             millis() - ultimoCambio > 50) {
    // RILASCIO: creduto subito,
    // poi 50 ms di blocco
    statoPremuto = false;
    ultimoCambio = millis();
    doOnRise();
  }
}
```

</td>
</tr>
</table>

**Esempio senza `else if`: contatore a tre LED.** Qui l'azione è alla **pressione**, che nel lockout
è creduta subito: ogni pressione fa avanzare un contatore 0, 1, 2, 3, 0, ... e accende il LED
corrispondente (0 = tutti spenti). I due rami sono scritti come due `if` separati.

```cpp
const byte P1   = 2;
const byte LED1 = 11;
const byte LED2 = 12;
const byte LED3 = 13;
int click = 0;
bool statoPremuto = false;       // livello accettato
unsigned long ultimoCambio = 0;  // ultimo cambio accettato

void doOnRise() {
  // PRESSIONE (fronte di salita):
  // avanza il contatore e accende
  // il LED corrispondente
  click++;
  if (click > 3) click = 0;
  digitalWrite(LED1, click == 1);
  digitalWrite(LED2, click == 2);
  digitalWrite(LED3, click == 3);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
}

void loop() {
  byte valore = digitalRead(P1);

  if (valore == HIGH && !statoPremuto &&
      millis() - ultimoCambio > 50) {
    statoPremuto = true;         // pressione
    ultimoCambio = millis();
    doOnRise();
  }
  if (valore == LOW && statoPremuto &&
      millis() - ultimoCambio > 50) {
    statoPremuto = false;        // rilascio
    ultimoCambio = millis();
  }
}
```

**Perché funziona anche senza `else`.** I due `if` non possono essere veri nello stesso giro, per due motivi:
- chiedono livelli opposti: il primo `valore == HIGH`, il secondo `valore == LOW`, e `valore` è letto una
  sola volta per giro, quindi non cambia fra i due controlli;
- se il primo scatta, aggiorna `ultimoCambio`, e nel secondo `millis() - ultimoCambio` vale circa 0: il
  blocco di 50 ms lo esclude comunque.

L'`else` quindi è già implicito nelle condizioni; scriverlo serve solo a renderlo esplicito a chi legge.
Unendo i due rami si torna al singolo `if` del lockout: `statoPremuto` fa la parte di `stabile`, e la
condizione `val != stabile` riassume le due coppie "HIGH e non premuto" e "LOW e premuto".

> L'azione alla pressione è un'eccezione rispetto al resto di questa dispensa. Va bene qui perché il
> lockout crede subito alla pressione; il prezzo è che uno spike alto a pulsante rilasciato fa avanzare
> il contatore. Se l'ingresso è disturbato conviene `changed()` (sezione 3), che conferma anche la
> pressione. Perché di solito si agisce al rilascio: [debounce-fenomeni.md, sezioni 5 e 6](debounce-fenomeni.md#5-pressione-o-rilascio-quando-agire).

## 5. Versione non bloccante con DiffTimer

> **Rileva:** rimbalzi alla pressione e al rilascio, buco a pulsante premuto. **Non rileva:** spike a riposo (pressione e rilascio falsi).
>
> **Prontezza** sulla pressione, riconosciuta alla prima lettura alta. **Sicurezza** sul rilascio, confermato da 50 ms di livello basso: l'azione arriva 50 ms dopo l'ultimo rimbalzo.
>
> **Applicazioni tipiche:** pulsanti di pannelli e menu dove serve una risposta pronta alla pressione, toggle con pulsanti in buono stato e cavi corti: è la scelta di base delle esercitazioni. Nelle tastiere con firmware QMK esiste come modalità asimmetrica: pressione subito, rilascio confermato.

`start()` non fa nulla se il timer è già attivo, quindi si può chiamare a ogni giro. A timer
fermo e azzerato `get()` restituisce 0: non serve controllare `timerState`.

<p align="center">
  <img src="img/debounce-difftimer-pulldown.gif" alt="Animazione del debounce con DiffTimer (pull-down)" width="900">
</p>

Con il pull-up il comportamento è identico con i livelli invertiti: il pulsante premuto legge LOW, la pressione è un fronte di discesa e il rilascio un fronte di salita.

L'animazione mostra la versione completa della dispensa principale, con `doOnRise()` e il controllo su `timerState` alla pressione; qui quella parte manca, ma rimbalzi, disturbo e conferma del rilascio si comportano allo stesso modo.

<table>
<tr>
<th>Pull-down: azione sul fronte di discesa</th>
<th>Pull-up: azione sul fronte di salita</th>
</tr>
<tr>
<td>

```cpp
#include "urutils.h"

const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
DiffTimer debt;

void doOnFall() {
  // RILASCIO (fronte di discesa):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (digitalRead(P1) == HIGH) {
    debt.start();  // no-op se attivo
    debt.reset();
  } else if (debt.get() > 50) {
    debt.stop();
    debt.reset();
    doOnFall();
  }
}
```

</td>
<td>

```cpp
#include "urutils.h"

const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;
DiffTimer debt;

void doOnRise() {
  // RILASCIO (fronte di salita):
  // qui vanno le azioni al rilascio.
  // Esempio: toggle, inverte lo
  // stato del LED a ogni rilascio.
  stato = !stato;
  digitalWrite(LED, stato);
}

void setup() {
  pinMode(P1, INPUT_PULLUP);
  pinMode(LED, OUTPUT);
}

void loop() {
  if (digitalRead(P1) == LOW) {
    debt.start();  // no-op se attivo
    debt.reset();
  } else if (debt.get() > 50) {
    debt.stop();
    debt.reset();
    doOnRise();
  }
}
```

</td>
</tr>
</table>


## Considerazioni finali: quale tecnica scegliere

**Il limite di fondo, comune a tutte le tecniche.** Ogni antirimbalzo stabilisce un tempo minimo, ad esempio 50 msec, oltre il quale un'apertura del contatto viene considerata un rilascio vero. Un disturbo che apre il contatto per più di quel tempo non si distingue da un rilascio breve: vale per il polling, per lo schedulatore e per gli interrupt. Nel seguito si dà per scontato che questo limite sia superato scegliendo un tempo adatto alla qualità del pulsante: abbastanza lungo da coprire i suoi rimbalzi e i suoi disturbi, abbastanza corto da non perdere le pressioni rapide.

**Il polling veloce con il timer che riparte è la tecnica più pronta fra quelle robuste ai rimbalzi.** (Contro uno spike a pulsante rilasciato serve invece il livello stabile, `changed()` o `Debouncer` di `urutils`.) È la versione in cui il ```loop()``` legge il pulsante a ogni giro e il timer riparte a ogni lettura "premuto" (```finePressione = millis()``` fuori dall'```if```):
- guarda il pulsante in continuazione: un disturbo breve a pulsante premuto viene visto di sicuro, ma fa solo ripartire il conteggio;
- il rilascio è accettato solo se il pin è rimasto basso per **tutto** il tempo di antirimbalzo: la decisione non dipende da dove cade il disturbo;
- la pressione è riconosciuta alla prima lettura alta, il rilascio dopo il tempo di antirimbalzo.

La condizione è che il ```loop()``` resti veloce: con ```delay()``` o funzioni lente le letture si diradano e il polling si comporta come uno schedulatore.

**Lo schedulatore (time tick)** legge il pulsante solo ogni ```TBASE```. È immune ai rimbalzi perché tra una lettura e l'altra non li vede, e per lo stesso motivo di solito non vede nemmeno i disturbi brevi a pulsante premuto; se però una lettura cade proprio dentro un disturbo, il toggle scatta due volte (la probabilità è circa la durata del disturbo divisa per ```TBASE```). Si può ridurre il rischio accettando un nuovo livello solo dopo N letture uguali consecutive: il tempo minimo di un rilascio vero diventa N × ```TBASE```. È un'approssimazione, con il campionamento rado, di ciò che il polling veloce fa con il campionamento continuo.

**Il livello stabile (`changed()`)** fa la stessa cosa del polling veloce, ma in **tutte e due** le direzioni: anche la pressione viene accettata solo dopo il tempo di antirimbalzo di livello fermo. Il polling veloce, gli interrupt e le tecniche bloccanti accettano la pressione alla prima lettura alta, quindi uno spike alto a pulsante rilasciato (tipico del pull-down con cavi lunghi, perché a riposo il pin è tenuto basso solo dalla resistenza) diventa una pressione e un rilascio falsi; il livello stabile lo scarta. Il prezzo è un ritardo pari al tempo di antirimbalzo anche sulla pressione, e la perdita delle pressioni più brevi di quel tempo. È la scelta giusta quando l'ingresso arriva da lontano o in un ambiente disturbato, ad esempio i sensori di un nastro trasportatore.

**In pratica: quale tecnica per quale situazione.**

| Situazione | Tecnica | Perché |
| --- | --- | --- |
| Esercitazioni, toggle e menu con pulsanti in buono stato e cavi corti | Timer che riparte ([1](#1-versione-non-bloccante-con-millis), [5](#5-versione-non-bloccante-con-difftimer)) | pressione pronta, rilascio confermato |
| Contatori, start di una macchina, cavi lunghi o vicino a motori, sensori che contano pezzi | Livello stabile ([3](#3-versione-non-bloccante-a-livello-stabile-con-changed)) | è l'unica che filtra anche lo spike a riposo |
| Giochi e comandi che devono partire senza ritardo, con un errore raro tollerato | Lockout ([4](#4-senza-conferma-il-primo-cambio-è-creduto-subito)) | la più pronta, in tutte e due le direzioni |
| Molti ingressi letti insieme, programma già organizzato a tempo base | Schedulatore ([2](#2-versione-con-schedulatore-non-bloccante)) | una lettura ogni `TBASE` per tutti gli ingressi |
| `loop()` lento o con elaborazioni pesanti | Interrupt su entrambi i fronti | vedono ogni fronte anche con il `loop()` lento |
| Programma semplice, con una sola attività | Tecniche bloccanti ([pulsanti-bloccanti.md](pulsanti-bloccanti.md)) | codice più corto, ma il `loop()` si ferma durante l'attesa |

**Gli interrupt su entrambi i fronti** fanno la stessa cosa del polling veloce: vedono ogni fronte, rimbalzi e disturbi compresi, e fanno ripartire il conteggio del tempo di antirimbalzo. In più funzionano anche quando il ```loop()``` è lento: sono la scelta giusta quando il ciclo principale ha altro di pesante da fare.

## Riferimenti

- [urutils.h](https://github.com/sebastianomelita/ArduinoBareMetal/blob/master/urutils.h): sorgente della libreria
- [pulsanti-rilascio.md](pulsanti-rilascio.md): versioni complete, con azione alla pressione e al rilascio
- [toggle-blink-pulldown.md](toggle-blink-pulldown.md): toggle e blink come due task concorrenti
- [pulsanti-bloccanti.md](pulsanti-bloccanti.md): tecniche bloccanti
