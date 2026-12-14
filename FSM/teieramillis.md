>[Torna all'indice generale](/indexstatifiniti.md)

# **TEIERA AUTOMATICA (versione non bloccante con millis)**

Scrivere un programma che realizzi una teiera automatica tale che:
- si accenda premendo il pulsante A, alla cui pressione si mette a blinkare il led S di stato dell'acqua che così indica che la temperatura ancora non è quella giusta. 
- Una pressione del pulsante A mentre il led S blinka non ha alcun effetto.
- l'acqua è a temperatura quando, dopo 10 secondi, il led S non blinka più ma è a luminosità fissa
- premere il pulsante A con il led S fisso mette in azione la erogazione del te da un ugello, segnalata da un led E acceso
- l'erogazione termina dopo 3 secondi, passati i quali il led E si spegne.
- una pressione prolungata del pulsante A (più di 3 secondi) spegne la teiera disattivando tutti i led.

Questa versione rifà l'esercizio della [teiera](/teiera.md) con questi criteri:
- il pulsante è letto **senza bloccare** il `loop()`, con la tecnica di [Rilascio non bloccante con millis()](/pulsanti-rilascio-corte.md#1-versione-non-bloccante-con-millis): pressione riconosciuta subito, rilascio confermato dopo 50 ms di livello basso;
- la pressione **breve o lunga** si decide al rilascio, misurando la durata con `finePressione - inizioPressione`, come in [Pressioni lunghe e conteggio](/pressioni-lunghe-conteggio.md) (sezione 2);
- tutti i **timer** sono istanti salvati con `millis()` e controllati con `millis() - inizioStato >= T`, senza librerie;
- la FSM è uno `switch` sugli stati con, dentro ogni `case`, un `if ... else if` sugli ingressi.

Prima di tutto, identifico gli stati presenti nel programma:
1. SPENTO - La teiera è spenta (tutti i led spenti)
2. RISCALDAMENTO - L'acqua si sta riscaldando (led S lampeggia)
3. BOLLITURA - L'acqua ha raggiunto la temperatura (led S fisso)
4. EROGAZIONE - Erogazione del tè in corso (led S fisso, led E acceso)

Gli input del sistema sono:
- **rilascio breve** del pulsante A: `rilascio && durata < 3000`
- **rilascio lungo** del pulsante A: `rilascio && durata >= 3000`
- **fine riscaldamento**: `millis() - inizioStato >= 10000`
- **fine erogazione**: `millis() - inizioStato >= 3000`

Il testo dice che la pressione prolungata "spegne la teiera" senza limitarla a uno stato: qui vale **in tutti gli stati** (nella versione originale era gestita solo in BOLLITURA). In SPENTO lascia la teiera spenta: per accenderla serve una pressione breve.

Per dettagli sulle macchine a stati finiti (o FSM) vedi [FSM](/indexstatifiniti.md) e [Linee guida FSM](/statifinitisviluppo.md)

**Collegamenti** (Arduino Uno): pulsante A sul pin 2, verso 5V, con pull-down da 10 kΩ verso GND (premuto = `HIGH`); led S sul pin 12 e led E sul pin 13, ciascuno con una resistenza da 220 Ω.

### **TABELLA DI TRANSIZIONE**

Ecco la tabella di transizione di Mealy:

| Stato attuale | Input | Stato prossimo | Output / azioni |
|---------------|-------|---------------|--------|
| qualsiasi | rilascio lungo (≥ 3 s) | SPENTO | Led S e Led E spenti |
| SPENTO | rilascio breve | RISCALDAMENTO | Led S acceso, poi lampeggiante; `inizioStato = millis()`, `tBlink = millis()` |
| RISCALDAMENTO | nessun ingresso | RISCALDAMENTO | Led S lampeggiante (cambia ogni 1 s) |
| RISCALDAMENTO | rilascio breve | RISCALDAMENTO | nessun effetto |
| RISCALDAMENTO | 10 s trascorsi | BOLLITURA | Led S fisso |
| BOLLITURA | rilascio breve | EROGAZIONE | Led E acceso; `inizioStato = millis()` |
| EROGAZIONE | rilascio breve | EROGAZIONE | nessun effetto |
| EROGAZIONE | 3 s trascorsi | BOLLITURA | Led E spento, Led S fisso |

Le righe "nessun effetto" sono archi che tornano sullo stato stesso: nel codice, in quegli stati, la variabile `rilascio` semplicemente non viene guardata.

### **DIAGRAMMA DI MEALY DELLE TRANSIZIONI**

```mermaid
%%{init: {'theme': 'default', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#f4f4f4', 'tertiaryColor': '#ffffff' }}}%%
stateDiagram-v2
    [*] --> SPENTO

    SPENTO --> RISCALDAMENTO : rilascio breve / Led S lampeggiante
    SPENTO --> SPENTO : rilascio lungo / Led spenti

    RISCALDAMENTO --> RISCALDAMENTO : nessun ingresso / Led S lampeggiante
    RISCALDAMENTO --> RISCALDAMENTO : rilascio breve / nessun effetto
    RISCALDAMENTO --> BOLLITURA : 10 s trascorsi / Led S fisso
    RISCALDAMENTO --> SPENTO : rilascio lungo / Led spenti

    BOLLITURA --> EROGAZIONE : rilascio breve / Led E acceso
    BOLLITURA --> SPENTO : rilascio lungo / Led spenti

    EROGAZIONE --> EROGAZIONE : rilascio breve / nessun effetto
    EROGAZIONE --> BOLLITURA : 3 s trascorsi / Led E spento, Led S fisso
    EROGAZIONE --> SPENTO : rilascio lungo / Led spenti
```

### **SCELTA DELL'APPROCCIO**

- **Prima gli stati:** ogni stato ha al massimo due ingressi attivi e i due timer valgono ciascuno in un solo stato, quindi si usa uno `switch` sugli stati.
- **Regola semplificativa:** il rilascio lungo porta **sempre** a SPENTO, qualunque sia lo stato di partenza. Per le [Linee guida FSM](statifinitisviluppo.md) non serve controllare lo stato corrente: questo ingresso si gestisce **fuori** dallo `switch`, nel primo ramo di un `if ... else`. Dentro lo `switch`, quindi, ogni `rilascio` è sicuramente breve.
- **Mutua esclusione:** il pulsante si legge una sola volta per giro con `rilascioA()`, e in ogni `case` gli ingressi sono valutati con un unico `if ... else if`.

### **DIFFERENZE RISPETTO ALLA VERSIONE ORIGINALE**

| Versione originale | Questa versione |
| --- | --- |
| `waitUntilInputLow()` aspetta il rilascio: per tutta la pressione (fino a più di 3 s) il `loop()` è fermo e nessun altro compito può avanzare | `rilascioA()` non blocca mai: timer, lampeggi ed eventuali altri compiti continuano anche a pulsante premuto |
| pressione lunga misurata con un timer avviato all'inizio e letto dopo l'attesa | durata misurata come `finePressione - inizioPressione`, senza i 50 ms di conferma del rilascio |
| pressione lunga gestita solo in BOLLITURA | pressione lunga valida in tutti gli stati, fuori dallo `switch` (regola semplificativa) |
| timer `DiffTimer` di `urutils.h` con `start()`, `reset()`, `stop()`, `get()` | istanti salvati con `millis()`, nessuna libreria |
| `if ... else if` sugli stati, con `delay(10)` alla fine del `loop()` | `switch` sugli stati, nessun `delay()` |

### **CODICE ARDUINO**

```C++
/*
 TEIERA AUTOMATICA - versione non bloccante con millis()
 Scrivere un programma che realizzi una teiera automatica tale che:
 - si accenda premendo il pulsante A, alla cui pressione si mette a blinkare il led S di stato
   dell'acqua che cosi' indica che la temperatura ancora non e' quella giusta.
 - Una pressione del pulsante A mentre il led S blinka non ha alcun effetto.
 - l'acqua e' a temperatura quando, dopo 10 secondi, il led S non blinka piu' ma e' a luminosita' fissa
 - premere il pulsante A con il led S fisso mette in azione la erogazione del te da un ugello,
   segnalata da un led E acceso
 - l'erogazione termina dopo 3 secondi, passati i quali il led E si spegne.
 - una pressione prolungata del pulsante A (piu' di 3 secondi) spegne la teiera disattivando tutti i led.
*/

// ----- collegamenti -----
const byte pulsanteA = 2;   // pull-down esterno: premuto = HIGH
const byte led_S = 12;      // stato dell'acqua
const byte led_E = 13;      // erogazione

// ----- costanti di tempo (ms) -----
const unsigned long TDEB = 50;             // livello basso che conferma il rilascio
const unsigned long TLUNGA = 3000;         // pressione prolungata: spegnimento
const unsigned long T_RISCALDAMENTO = 10000;
const unsigned long T_EROGAZIONE = 3000;
const unsigned long T_BLINK = 1000;        // semiperiodo del lampeggio di S

// ----- stati -----
enum Stati {
  SPENTO,         // tutti i led spenti
  RISCALDAMENTO,  // led S lampeggiante
  BOLLITURA,      // led S fisso: acqua a temperatura
  EROGAZIONE      // led S fisso e led E acceso per 3 s
};

byte stato;

// ----- timer con millis() -----
unsigned long inizioStato = 0;  // istante di ingresso nello stato corrente
unsigned long tBlink = 0;       // istante dell'ultimo cambio del led S

// ----- pulsante: millis(), pressione subito e rilascio confermato -----
bool pressioneIniziata = false;     // pressione iniziata, fine non ancora confermata
unsigned long finePressione = 0;    // ultima lettura "premuto"
unsigned long inizioPressione = 0;  // istante della pressione
unsigned long durata = 0;           // durata dell'ultima pressione rilasciata

// Compito del pulsante: restituisce true una sola volta, al rilascio confermato.
// Non blocca mai il loop(). Al rilascio "durata" vale finePressione - inizioPressione.
bool rilascioA() {
  if (digitalRead(pulsanteA) == HIGH) {
    if (!pressioneIniziata) {          // prima lettura alta: pressione
      pressioneIniziata = true;
      inizioPressione = millis();
    }
    finePressione = millis();          // a ogni lettura alta il timer riparte
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;         // basso da piu' di 50 ms: rilascio
    durata = finePressione - inizioPressione;
    return true;
  }
  return false;
}

void blink(byte led) {
  digitalWrite(led, !digitalRead(led));
}

void setup() {
  pinMode(pulsanteA, INPUT);
  pinMode(led_S, OUTPUT);
  pinMode(led_E, OUTPUT);
  Serial.begin(115200);
  digitalWrite(led_S, LOW);
  digitalWrite(led_E, LOW);
  stato = SPENTO;                      // inizialmente l'acqua e' fredda
  Serial.println("SPENTO");
}

void loop() {
  bool rilascio = rilascioA();         // compito 1: il pulsante, letto una volta per giro

  // compito 2: la FSM
  // Regola semplificativa: la pressione lunga porta SEMPRE a SPENTO, da qualunque stato,
  // quindi si gestisce fuori dallo switch, senza guardare lo stato corrente.
  if (rilascio && durata >= TLUNGA) {
    digitalWrite(led_S, LOW);
    digitalWrite(led_E, LOW);
    stato = SPENTO;
    Serial.println("SPENTO");
  }
  else {
    switch (stato) {

      case SPENTO:
        // pressione breve -> RISCALDAMENTO
        if (rilascio) {
          digitalWrite(led_S, HIGH);   // il lampeggio parte con S acceso
          inizioStato = millis();
          tBlink = millis();
          stato = RISCALDAMENTO;
          Serial.println("RISCALDAMENTO");
        }
        break;

      case RISCALDAMENTO:
        // la pressione breve qui non ha effetto: non si guarda "rilascio"
        // timer di 10 s scaduto -> BOLLITURA
        if (millis() - inizioStato >= T_RISCALDAMENTO) {
          digitalWrite(led_S, HIGH);   // S fisso
          stato = BOLLITURA;
          Serial.println("BOLLITURA");
        }
        // nessun ingresso: S lampeggia
        else if (millis() - tBlink >= T_BLINK) {
          tBlink = millis();
          blink(led_S);
        }
        break;

      case BOLLITURA:
        // pressione breve -> EROGAZIONE
        if (rilascio) {
          digitalWrite(led_E, HIGH);
          inizioStato = millis();
          stato = EROGAZIONE;
          Serial.println("EROGAZIONE");
        }
        break;

      case EROGAZIONE:
        // la pressione breve qui non ha effetto
        // timer di 3 s scaduto -> BOLLITURA
        if (millis() - inizioStato >= T_EROGAZIONE) {
          digitalWrite(led_E, LOW);
          stato = BOLLITURA;
          Serial.println("BOLLITURA");
        }
        break;
    }
  }
}
```

### **COLLAUDO**

| Prova | Azione | Comportamento atteso |
| --- | --- | --- |
| Accensione | pressione breve in SPENTO | RISCALDAMENTO, led S lampeggia ogni 1 s |
| Pressione durante il lampeggio | pressione breve in RISCALDAMENTO | nessun effetto, il lampeggio continua |
| Acqua a temperatura | attendere 10 s | BOLLITURA, led S fisso |
| Erogazione | pressione breve in BOLLITURA | led E acceso per 3 s, poi BOLLITURA |
| Pressione durante l'erogazione | pressione breve in EROGAZIONE | nessun effetto, E si spegne comunque dopo 3 s |
| Spegnimento | pressione di 3,5 s in BOLLITURA | SPENTO, tutti i led spenti |
| Spegnimento anticipato | pressione di 3,2 s in RISCALDAMENTO | SPENTO; una pressione breve riaccende e il riscaldamento riparte da 10 s |

>[Torna all'indice generale](/indexstatifiniti.md)
