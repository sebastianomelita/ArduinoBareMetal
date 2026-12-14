>[Torna all'indice generale](/indexstatifiniti.md)

# **PALESTRA PER CANI (versione non bloccante con millis)**

 Realizzare una palestra per cani che funzioni in questo modo:
- un osso da mordere viene portato ad una certa altezza tramite un motore che agisce per 5 secondi. 
- il cane salta, afferra l'oggetto con i denti e fa scattare un interruttore (con memoria) che conta le prese.
- dopo tre prese con successo consecutive l'osso viene fatto salire di una altezza corrispondente ad altri 5 secondi
- il processo ricomincia fino a 3 step consecutivi, cioè 15 secondi complessivi.
- dopo l'osso scende ad un'altezza di 5 secondi e viene rilasciato un croccantino.
- tre led diversi (giallo, rosso e verde) indicano le tre altezze, un led indica i croccantini pronti.
- se entro dieci secondi il cane non  effettua un tentativo, si da per scontato che rinuncia e si riparte, 
  col conteggio delle prese azzerato, dal livello più basso.

Questa versione rifà l'esercizio della [palestra per cani](/palestracani.md) con questi criteri:
- l'interruttore è letto **senza bloccare** il `loop()`, con la tecnica di [Rilascio non bloccante con millis()](/pulsanti-rilascio-corte.md#1-versione-non-bloccante-con-millis): presa riconosciuta subito, rilascio confermato dopo 50 ms di livello basso;
- tutti i **timer**, compresi i movimenti del motore, sono istanti salvati con `millis()` e controllati con `millis() - inizioStato >= T`: nessun `delay()` e nessuna libreria;
- la FSM è uno `switch` sugli stati con, dentro ogni `case`, un `if ... else if` sugli ingressi.

Per dettagli sulle macchine a stati finiti (o FSM) vedi [FSM](/indexstatifiniti.md) e [Linee guida FSM](/statifinitisviluppo.md)

## **Analisi**

### **Stati e proprietà**

Nella versione originale i movimenti del motore sono `delay()`: durante una discesa di 10 s il programma è fermo. Senza `delay()` un movimento dura molti giri di `loop()`, nei quali il sistema risponde in modo diverso (le prese non contano, la rinuncia non scatta), quindi **il movimento diventa uno stato**.

I tre livelli invece rispondono agli stessi ingressi nello stesso modo: sono una **proprietà** dello stato, non tre stati (vedi la sezione *Stati* delle [Linee guida FSM](/statifinitisviluppo.md)).

1. SALITA - motore up per 5 s: l'osso sale di un livello (stato iniziale: all'accensione l'osso è a terra e sale al livello 1)
2. GIOCO - osso fermo, si contano le prese. Proprietà: `livello ∈ {1, 2, 3}`, mostrato dai led a barra
3. DISCESA - motore down fino al livello 1, per 5 s per ogni livello da scendere. Proprietà: `premio`, vero se alla fine si rilascia il croccantino

### **Ingressi**

| Ingresso | Come si rileva | Dove ha effetto |
| --- | --- | --- |
| presa | `presa` (rilascio confermato dell'interruttore) | GIOCO |
| contatore delle prese | `prese < 2` oppure terza presa | GIOCO |
| livello | `livello < 3` oppure livello massimo | GIOCO |
| rinuncia | `!pressioneIniziata && millis() - inizioStato >= 10000` | GIOCO |
| fine salita | `millis() - inizioStato >= 5000` | SALITA |
| fine discesa | `millis() - inizioStato >= durataDiscesa` | DISCESA |

Il contatore delle prese è un ingresso a due valori, come suggeriscono le linee guida per i contatori. In GIOCO il timer della rinuncia riparte a ogni presa: per 10 s il cane non ha più fatto tentativi. Il timer non scade mentre l'interruttore è ancora premuto, perché il cane sta tenendo l'osso. Le prese durante SALITA e DISCESA non contano: in quegli stati il codice non guarda la variabile `presa`.

### **Uscite**

- led di livello 1, 2, 3 accesi "a barra" (`paintBar(livello)`)
- led `up` e `down`: motore in salita o in discesa
- led croccantino: acceso quando il croccantino viene rilasciato, spento alla presa successiva

## **TABELLA DI TRANSIZIONE**

Ecco la tabella di transizione di Mealy (`T_STEP` = 5 s):

| Stato attuale | Input | Stato prossimo | Output / azioni |
|---------------|-------|---------------|--------|
| SALITA | 5 s trascorsi | GIOCO | motore up spento; `livello++`; `paintBar(livello)`; `prese = 0`; `inizioStato = millis()` |
| GIOCO | presa, `prese < 2` | GIOCO | `prese++`; led croccantino spento; `inizioStato = millis()` |
| GIOCO | terza presa, `livello < 3` | SALITA | led croccantino spento; motore up acceso; `inizioStato = millis()` |
| GIOCO | terza presa, `livello == 3` | DISCESA | led croccantino spento; `premio = true`; `durataDiscesa = 5 s × (livello - 1)`; motore down acceso; `inizioStato = millis()` |
| GIOCO | 10 s senza prese, `livello > 1` | DISCESA | `premio = false`; `durataDiscesa = 5 s × (livello - 1)`; motore down acceso; `inizioStato = millis()` |
| GIOCO | 10 s senza prese, `livello == 1` | GIOCO | `prese = 0`; `inizioStato = millis()` |
| DISCESA | `durataDiscesa` trascorsa | GIOCO | motore down spento; `livello = 1`; `paintBar(1)`; `prese = 0`; se `premio` led croccantino acceso; `inizioStato = millis()` |

Dal livello 3 la discesa dura 10 s e porta l'osso all'altezza di 5 s, cioè al livello 1, come chiede il testo.

## **Diagramma degli stati**

```mermaid
%%{init: {'theme': 'default', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#f4f4f4', 'tertiaryColor': '#ffffff' }}}%%
stateDiagram-v2
    [*] --> SALITA : accensione / motore up

    SALITA --> GIOCO : 5 s trascorsi / livello++, prese = 0

    GIOCO --> GIOCO : presa, prese < 2 / prese++
    GIOCO --> SALITA : terza presa, livello < 3 / motore up
    GIOCO --> DISCESA : terza presa, livello 3 / motore down, premio
    GIOCO --> DISCESA : 10 s senza prese, livello > 1 / motore down
    GIOCO --> GIOCO : 10 s senza prese, livello 1 / prese = 0

    DISCESA --> GIOCO : discesa finita / livello = 1, croccantino se premio

    note right of GIOCO
        livello 1: LED1
        livello 2: LED1 e LED2
        livello 3: LED1, LED2 e LED3
    end note
```

## **Scelta dell'approccio**

- **Prima gli stati:** gli stati sono solo 3 e quasi tutti gli ingressi si addensano su GIOCO. SALITA e DISCESA hanno un solo ingresso ciascuna, il loro timer.
- **Logica mutuamente esclusiva:** in GIOCO i cinque casi (presa con i due valori del contatore e del livello, rinuncia ai due livelli) sono un unico `if ... else if`, senza `if` annidati. L'ordine conta: le prese vengono prima della rinuncia.
- **Azioni comuni:** le due transizioni verso DISCESA differiscono solo per `premio`, quindi condividono la funzione `avviaDiscesa(premio)`.

## **Differenze rispetto alla versione originale**

| Versione originale | Questa versione |
| --- | --- |
| movimenti del motore con `delay()` da 3 a 9 s: il programma è fermo e non legge l'interruttore | movimenti come stati SALITA e DISCESA, con timer `millis()` |
| un solo blocco di codice guidato dalla variabile `level`, stati impliciti | FSM esplicita: `switch` su 3 stati, `livello` come proprietà |
| `waitUntilInputLow()` aspetta il rilascio dell'osso | `presaP()` non blocca mai |
| timer `DiffTimer` di `urutils.h` | istanti salvati con `millis()`, nessuna libreria |
| passi del motore da 3 s; osso già al livello 1 all'accensione | passi da 5 s come nel testo; salita iniziale di 5 s |
| nessun led per il croccantino | led croccantino sul pin 7 |

## **Codice Arduino**

```C++
/*
 PALESTRA PER CANI - versione non bloccante con millis()
 Realizzare una palestra per cani che funzioni in questo modo:
 - un osso da mordere viene portato ad una certa altezza tramite un motore che agisce per 5 secondi.
 - il cane salta, afferra l'oggetto con i denti e fa scattare un interruttore (con memoria) che conta le prese.
 - dopo tre prese con successo consecutive l'osso viene fatto salire di una altezza corrispondente ad altri 5 secondi
 - il processo ricomincia fino a 3 step consecutivi, cioe' 15 secondi complessivi.
 - dopo l'osso scende ad un'altezza di 5 secondi e viene rilasciato un croccantino.
 - tre led diversi (giallo, rosso e verde) indicano le tre altezze, un led indica i croccantini pronti.
 - se entro dieci secondi il cane non effettua un tentativo, si da per scontato che rinuncia e si riparte,
   col conteggio delle prese azzerato, dal livello piu' basso.
*/

// ----- collegamenti -----
const byte sensore = 2;          // interruttore delle prese (pull-down esterno: premuto = HIGH)
const byte led_1 = 13;           // indicatore di livello 1
const byte led_2 = 12;           // indicatore di livello 2
const byte led_3 = 4;            // indicatore di livello 3
const byte led_up = 5;           // motore in salita
const byte led_down = 3;         // motore in discesa
const byte led_croccantino = 7;  // croccantino pronto
const byte ledLivello[3] = {led_1, led_2, led_3};

// ----- costanti -----
const unsigned long TDEB = 50;           // livello basso che conferma il rilascio
const unsigned long T_STEP = 5000;       // durata del motore per un livello
const unsigned long T_RINUNCIA = 10000;  // senza tentativi per 10 s: il cane rinuncia
const byte PRESE_PER_LIVELLO = 3;
const byte LIVELLO_MAX = 3;

// ----- stati -----
enum Stati {
  SALITA,   // motore up per T_STEP: l'osso sale di un livello
  GIOCO,    // osso fermo al livello "livello", si contano le prese
  DISCESA   // motore down fino al livello 1
};

byte stato;
byte livello = 0;              // proprieta' di GIOCO: altezza dell'osso (0 = a terra, 1..3)
byte prese = 0;                // prese consecutive al livello attuale: e' un ingresso
bool premio = false;           // proprieta' di DISCESA: alla fine si rilascia il croccantino?
unsigned long durataDiscesa;   // 5 s per ogni livello da scendere

// ----- timer con millis() -----
unsigned long inizioStato = 0; // istante di ingresso nello stato (o dell'ultima presa in GIOCO)

// ----- interruttore: millis(), pressione subito e rilascio confermato -----
bool pressioneIniziata = false;    // presa iniziata, rilascio non ancora confermato
unsigned long finePressione = 0;   // ultima lettura "premuto"

// Compito dell'interruttore: restituisce true una sola volta, al rilascio confermato.
// Non blocca mai il loop().
bool presaP() {
  if (digitalRead(sensore) == HIGH) {
    pressioneIniziata = true;
    finePressione = millis();
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;     // basso da piu' di 50 ms: osso rilasciato
    return true;
  }
  return false;
}

// accende un led per ogni livello raggiunto (barra)
void paintBar(byte n) {
  for (byte i = 0; i < 3; i++) {
    digitalWrite(ledLivello[i], i < n ? HIGH : LOW);
  }
}

// azioni comuni alle transizioni che entrano in DISCESA
void avviaDiscesa(bool conPremio) {
  premio = conPremio;
  durataDiscesa = T_STEP * (livello - 1);
  digitalWrite(led_down, HIGH);
  inizioStato = millis();
  stato = DISCESA;
  Serial.print("DISCESA di ");
  Serial.print(durataDiscesa);
  Serial.println(conPremio ? " ms, poi croccantino" : " ms (rinuncia)");
}

void setup() {
  pinMode(sensore, INPUT);
  for (byte i = 0; i < 3; i++) pinMode(ledLivello[i], OUTPUT);
  pinMode(led_up, OUTPUT);
  pinMode(led_down, OUTPUT);
  pinMode(led_croccantino, OUTPUT);
  Serial.begin(115200);
  paintBar(0);
  // all'accensione l'osso e' a terra: il motore lo porta al livello 1 in 5 s
  digitalWrite(led_up, HIGH);
  inizioStato = millis();
  stato = SALITA;
  Serial.println("SALITA verso il livello 1");
}

void loop() {
  bool presa = presaP();           // compito 1: l'interruttore, letto una volta per giro

  switch (stato) {                 // compito 2: la FSM

    case SALITA:
      // le prese durante il movimento non contano: non si guarda "presa"
      // motore acceso per T_STEP -> GIOCO al livello successivo
      if (millis() - inizioStato >= T_STEP) {
        digitalWrite(led_up, LOW);
        livello++;
        paintBar(livello);
        prese = 0;
        inizioStato = millis();    // parte il timer della rinuncia
        stato = GIOCO;
        Serial.print("GIOCO livello ");
        Serial.println(livello);
      }
      break;

    case GIOCO:
      // presa, non ancora la terza -> GIOCO (conta la presa)
      if (presa && prese < PRESE_PER_LIVELLO - 1) {
        prese++;
        digitalWrite(led_croccantino, LOW);   // il croccantino e' stato preso
        inizioStato = millis();               // il timer della rinuncia riparte
        Serial.print("Presa ");
        Serial.println(prese);
      }
      // terza presa, livello non massimo -> SALITA
      else if (presa && livello < LIVELLO_MAX) {
        digitalWrite(led_croccantino, LOW);
        digitalWrite(led_up, HIGH);
        inizioStato = millis();
        stato = SALITA;
        Serial.println("Presa 3: SALITA");
      }
      // terza presa al livello massimo -> DISCESA con premio
      else if (presa) {
        digitalWrite(led_croccantino, LOW);
        Serial.println("Presa 3 al livello massimo");
        avviaDiscesa(true);
      }
      // 10 s senza prese (e interruttore libero), livello > 1 -> DISCESA senza premio
      else if (!pressioneIniziata && millis() - inizioStato >= T_RINUNCIA && livello > 1) {
        avviaDiscesa(false);
      }
      // 10 s senza prese al livello 1 -> GIOCO (si azzerano le prese)
      else if (!pressioneIniziata && millis() - inizioStato >= T_RINUNCIA) {
        prese = 0;
        inizioStato = millis();
        Serial.println("Rinuncia: prese azzerate");
      }
      break;

    case DISCESA:
      // motore acceso per durataDiscesa -> GIOCO al livello 1
      if (millis() - inizioStato >= durataDiscesa) {
        digitalWrite(led_down, LOW);
        livello = 1;
        paintBar(livello);
        prese = 0;
        if (premio) {
          digitalWrite(led_croccantino, HIGH);  // croccantino rilasciato
        }
        inizioStato = millis();
        stato = GIOCO;
        Serial.println("GIOCO livello 1");
      }
      break;
  }
}
```

Collegamenti (Arduino Uno): interruttore sul pin 2 verso 5V con pull-down da 10 kΩ verso GND (premuto = `HIGH`); led di livello sui pin 13, 12, 4; led motore up sul pin 5 e down sul pin 3; led croccantino sul pin 7; ogni led con una resistenza da 220 Ω.

## **Collaudo**

| Prova | Azione | Comportamento atteso |
| --- | --- | --- |
| Accensione | nessuna | motore up per 5 s, poi GIOCO al livello 1 (LED1) |
| Salita | 3 prese al livello 1 | motore up per 5 s, poi livello 2 (LED1 e LED2) |
| Percorso completo | 3 prese ai livelli 1, 2 e 3 | dal livello 3 motore down per 10 s, poi livello 1 con led croccantino acceso |
| Croccantino preso | una presa dopo il premio | led croccantino spento, presa 1 |
| Rinuncia in alto | nessuna presa per 10 s al livello 2 | motore down per 5 s, livello 1, nessun croccantino |
| Rinuncia al livello 1 | nessuna presa per 10 s al livello 1 | prese azzerate, si resta al livello 1 |
| Prese durante il movimento | prese mentre il motore sale | ignorate: al livello 1 le prese ripartono da zero |

>[Torna all'indice generale](/indexstatifiniti.md)
