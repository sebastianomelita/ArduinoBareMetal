>[Torna all'indice](/indexpulsanti.md)

# Il lockout come macchina a stati (prima gli stati)

Questa dispensa riscrive il debounce **lockout** della sezione 4 di [pulsanti-rilascio.md](/pulsanti-rilascio.md)
come **macchina a stati finiti**, seguendo le convenzioni di [statifinitisviluppo.md](/statifinitisviluppo.md),
nella forma **prima gli stati**: uno `switch` sullo stato corrente, e dentro ogni `case` solo gli ingressi
che contano in quello stato.

> **Rileva:** rimbalzi alla pressione e al rilascio. **Non rileva:** buco a pulsante premuto (rilascio e pressione falsi) e spike a riposo (pressione e rilascio falsi).
>
> **Prontezza** su pressione e rilascio, tutti e due creduti al primo cambio; dopo ogni cambio accettato, 50 ms di blocco.
>
> È lo stesso algoritmo della sezione 4: cambia solo la forma, che rende visibili gli stati nascosti nella condizione sul tempo.

> La versione a livello stabile, `changed()`, come macchina a stati: [debouncerFSM.md](/debouncerFSM.md)
> I fenomeni da filtrare (rimbalzi, buchi, spike): [debounce-fenomeni.md](/debounce-fenomeni.md)

## 1. Gli stati

Nel codice della sezione 4 la macchina c'è già, ma è **compressa**: gli stati "bloccati" non hanno un
nome, sono solo la condizione `millis() - t0 > 50` ancora falsa. Scritti per esteso, gli stati sono quattro:

| Stato | Significato | Il pin conta? |
| --- | --- | --- |
| `RILASCIATO` | riposo, in attesa di una pressione | sì |
| `PREMUTO_BLOCCATO` | pressione appena accettata, 50 ms in cui i rimbalzi sono ignorati | no |
| `PREMUTO` | pulsante premuto, in attesa del rilascio | sì |
| `RILASCIATO_BLOCCATO` | rilascio appena accettato, 50 ms in cui i rimbalzi sono ignorati | no |

Gli ingressi sono due: il **livello del pin** e lo **scadere del timer** di 50 ms. Il pin conta solo
negli stati stabili, il timer solo in quelli bloccati: in ogni stato c'è **un solo** ingresso da guardare.

## 2. Diagramma degli stati

```mermaid
%%{init: {'theme': 'default', 'themeVariables': {'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000'}}}%%
stateDiagram-v2
    [*] --> RILASCIATO
    RILASCIATO --> PREMUTO_BLOCCATO: pin HIGH / doOnRise()
    RILASCIATO --> RILASCIATO: pin LOW
    PREMUTO_BLOCCATO --> PREMUTO: 50 ms scaduti
    PREMUTO_BLOCCATO --> PREMUTO_BLOCCATO: rimbalzi ignorati
    PREMUTO --> RILASCIATO_BLOCCATO: pin LOW / doOnFall()
    PREMUTO --> PREMUTO: pin HIGH
    RILASCIATO_BLOCCATO --> RILASCIATO: 50 ms scaduti
    RILASCIATO_BLOCCATO --> RILASCIATO_BLOCCATO: rimbalzi ignorati
```

Come nelle convenzioni di [statifinitisviluppo.md](statifinitisviluppo.md), gli ingressi che in uno stato
non hanno effetto sono disegnati come **autoanelli** e nel codice non compaiono.

## 3. Tabella delle transizioni (pull-down)

| Stato corrente | Ingresso | Uscita (azione) | Inizializzazione | Stato successivo |
| --- | --- | --- | --- | --- |
| `RILASCIATO` | pin HIGH | `doOnRise()`: pressione | `t0 = millis()` | `PREMUTO_BLOCCATO` |
| `PREMUTO_BLOCCATO` | `millis() - t0 > 50` | nessuna | nessuna | `PREMUTO` |
| `PREMUTO` | pin LOW | `doOnFall()`: rilascio | `t0 = millis()` | `RILASCIATO_BLOCCATO` |
| `RILASCIATO_BLOCCATO` | `millis() - t0 > 50` | nessuna | nessuna | `RILASCIATO` |

**Nel lockout l'azione avviene entrando nello stato bloccato**: pressione e rilascio sono creduti
subito, e il blocco viene **dopo**. Nella macchina di `changed()` è il contrario: gli stati intermedi
sono di **conferma** (ogni rimbalzo fa ripartire il timer o riporta indietro), e l'azione avviene
**uscendo** dallo stato intermedio, quando il livello è rimasto fermo per 50 ms.

## 4. Il codice

Ogni transizione segue i tre passi delle convenzioni: **stato successivo**, **uscite**,
**inizializzazione dello stato successivo** (qui il timer `t0`).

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
bool stato = LOW;          // stato LED
unsigned long t0 = 0;      // ultimo cambio
                           // accettato
typedef enum {
  RILASCIATO,
  PREMUTO_BLOCCATO,
  PREMUTO,
  RILASCIATO_BLOCCATO
} Stato;
Stato stato_corrente = RILASCIATO;

void doOnRise() {
  // PRESSIONE (fronte di salita):
  // creduta alla prima lettura HIGH.
  // Lasciatela vuota se non serve.
}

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
  byte val = digitalRead(P1);

  switch (stato_corrente) {
    case RILASCIATO:
      // Ingressi per RILASCIATO
      if (val == HIGH) {
        // Transizione stato successivo
        stato_corrente = PREMUTO_BLOCCATO;
        // Calcolo e impostazione uscite
        doOnRise();
        // Inizializzazione stato
        // successivo: parte il blocco
        t0 = millis();
      }
      break;

    case PREMUTO_BLOCCATO:
      // Ingressi per PREMUTO_BLOCCATO:
      // solo il timer, il pin
      // è ignorato (rimbalzi)
      if (millis() - t0 > 50) {
        // Transizione stato successivo
        stato_corrente = PREMUTO;
      }
      break;

    case PREMUTO:
      // Ingressi per PREMUTO
      if (val == LOW) {
        // Transizione stato successivo
        stato_corrente = RILASCIATO_BLOCCATO;
        // Calcolo e impostazione uscite
        doOnFall();
        // Inizializzazione stato
        // successivo: parte il blocco
        t0 = millis();
      }
      break;

    case RILASCIATO_BLOCCATO:
      // Ingressi per RILASCIATO_BLOCCATO:
      // solo il timer, il pin
      // è ignorato (rimbalzi)
      if (millis() - t0 > 50) {
        // Transizione stato successivo
        stato_corrente = RILASCIATO;
      }
      break;
  }
}
```

</td>
<td>

```cpp
const byte P1  = 2;
const byte LED = 13;
bool stato = LOW;          // stato LED
unsigned long t0 = 0;      // ultimo cambio
                           // accettato
typedef enum {
  RILASCIATO,
  PREMUTO_BLOCCATO,
  PREMUTO,
  RILASCIATO_BLOCCATO
} Stato;
Stato stato_corrente = RILASCIATO;

void doOnFall() {
  // PRESSIONE (fronte di discesa):
  // creduta alla prima lettura LOW.
  // Lasciatela vuota se non serve.
}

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
  byte val = digitalRead(P1);

  switch (stato_corrente) {
    case RILASCIATO:
      // Ingressi per RILASCIATO
      if (val == LOW) {
        // Transizione stato successivo
        stato_corrente = PREMUTO_BLOCCATO;
        // Calcolo e impostazione uscite
        doOnFall();
        // Inizializzazione stato
        // successivo: parte il blocco
        t0 = millis();
      }
      break;

    case PREMUTO_BLOCCATO:
      // Ingressi per PREMUTO_BLOCCATO:
      // solo il timer, il pin
      // è ignorato (rimbalzi)
      if (millis() - t0 > 50) {
        // Transizione stato successivo
        stato_corrente = PREMUTO;
      }
      break;

    case PREMUTO:
      // Ingressi per PREMUTO
      if (val == HIGH) {
        // Transizione stato successivo
        stato_corrente = RILASCIATO_BLOCCATO;
        // Calcolo e impostazione uscite
        doOnRise();
        // Inizializzazione stato
        // successivo: parte il blocco
        t0 = millis();
      }
      break;

    case RILASCIATO_BLOCCATO:
      // Ingressi per RILASCIATO_BLOCCATO:
      // solo il timer, il pin
      // è ignorato (rimbalzi)
      if (millis() - t0 > 50) {
        // Transizione stato successivo
        stato_corrente = RILASCIATO;
      }
      break;
  }
}
```

</td>
</tr>
</table>

Con il pull-up cambiano solo i livelli letti e i nomi delle callback: gli stati, la tabella e il
diagramma sono gli stessi, perché gli stati parlano di "premuto" e "rilasciato", non di HIGH e LOW.

## 5. Dalla macchina a stati al codice compatto

Il codice della sezione 4 di [pulsanti-rilascio.md](/pulsanti-rilascio.md) è questa stessa macchina con
gli stati **fusi a coppie**:

| Macchina a stati | Lockout compatto |
| --- | --- |
| `PREMUTO_BLOCCATO` e `PREMUTO` | `stabile == HIGH` |
| `RILASCIATO_BLOCCATO` e `RILASCIATO` | `stabile == LOW` |
| stato bloccato | `millis() - t0 > 50` ancora falsa |
| transizione verso lo stato bloccato | `if (val != stabile && millis() - t0 > 50)` |
| transizione bloccato → stabile | nessuna istruzione: basta che il tempo passi |

La forma compatta è più corta; la macchina a stati mostra **dove** il pin viene ignorato e **quando**
partono le azioni. È anche la forma più sicura da cui partire: l'errore tipico di chi scrive il
lockout a mano, salvare `t0` solo alla pressione, corrisponde a **dimenticare lo stato
`RILASCIATO_BLOCCATO`**, e con la tabella davanti una riga mancante salta all'occhio.

## 6. Perché prima gli stati

Le convenzioni di [statifinitisviluppo.md](/statifinitisviluppo.md) danno due criteri principali: si
raggruppa il codice intorno all'elemento **meno numeroso**, e la forma prima gli stati permette di
analizzare il `loop()` **uno stato alla volta**.

Qui gli ingressi sono pochi, ma in ogni stato **ne conta uno solo**, e ogni stato fa una cosa
diversa: aspetta il pin o aspetta il tempo. Con prima gli stati ogni `case` è una riga della tabella e
un nodo del diagramma, e il codice si legge come la specifica: "in questo stato, cosa può succedere?".
Con prima gli ingressi bisognerebbe chiedersi "il timer è scaduto?" anche negli stati in cui il timer
non conta, e mescolare in uno stesso ramo condizioni sul pin e sul tempo.

La forma prima gli ingressi conviene invece quando **uno stesso ingresso porta nello stesso stato da
molti stati diversi**, come un pulsante di emergenza o di reset: lì un solo ramo `if` sostituisce una
transizione ripetuta in ogni `case`. È la forma usata per `changed()` in [debouncerFSM.md](debouncerFSM.md).

## Riferimenti

- [statifinitisviluppo.md](/statifinitisviluppo.md): convenzioni per lo sviluppo di una macchina a stati
- [pulsanti-rilascio.md](/pulsanti-rilascio.md): il lockout in forma compatta (sezione 4) e le altre tecniche
- [pulsanti-rilascio-corte.md](/pulsanti-rilascio-corte.md): versioni corte, solo azione al rilascio
- [debouncerFSM.md](/debouncerFSM.md): `changed()` come macchina a stati

>[Torna all'indice](/indexpulsanti.md)
