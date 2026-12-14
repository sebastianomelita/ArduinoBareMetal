>[Torna all'indice generale](indexstatifiniti.md)

# **GIOCO DEI RIFLESSI**

## **Consegna**

Scrivere un programma che realizzi il **gioco dei riflessi** ("semaforo veloce") con un pulsante P e tre led (ROSSO, GIALLO, VERDE), tale che:

1. a riposo il led GIALLO lampeggia lentamente (cambia stato ogni 0,5 s): il gioco aspetta un giocatore;
2. a riposo, una **pressione lunga** di P (1 s o più, decisa al rilascio) azzera il record;
3. a riposo, **1, 2 o 3 clic** ravvicinati scelgono il numero di manche della partita: mentre si contano i clic il giallo resta acceso fisso, e la partita parte quando passano 400 ms senza nuovi clic (oltre 3 clic si gioca comunque 3 manche);
4. ogni manche comincia con il led ROSSO fisso per un tempo **casuale** fra 2 e 5 secondi; poi il rosso si spegne, si accende il VERDE e parte il cronometro;
5. il giocatore deve premere P il più velocemente possibile: il tempo di reazione, misurato all'istante in cui P viene **premuto** (non rilasciato), viene stampato sul monitor seriale e il VERDE lampeggia velocemente (ogni 0,1 s) per 3 secondi; se il tempo è il nuovo **record** lampeggia insieme al GIALLO;
6. se il giocatore preme P quando il rosso è ancora acceso commette una **falsa partenza**; se non preme entro 2 secondi dall'accensione del verde è **troppo lento**: in entrambi i casi il ROSSO lampeggia velocemente per 3 secondi;
7. dopo i 3 secondi di segnalazione si passa alla manche successiva; finita l'ultima, si stampa la **media** dei tempi validi e il gioco torna a riposo.

Il pulsante va letto senza mai bloccare il programma (niente `delay()` né attese sul rilascio), con la tecnica di [Rilascio non bloccante con millis()](/pulsanti-rilascio-corte.md#1-versione-non-bloccante-con-millis) e i gesti di [Pressioni lunghe e conteggio](/pressioni-lunghe-conteggio.md). Tutti i timer si realizzano con `millis()`, senza librerie.

**Collegamenti** (Arduino Uno):

| Componente | Pin | Note |
| --- | --- | --- |
| Pulsante P | 2 | a 5V, pull-down da 10 kΩ verso GND: premuto = `HIGH` |
| Led ROSSO | 12 | 220 Ω in serie, catodo a GND |
| Led GIALLO | 11 | 220 Ω in serie, catodo a GND |
| Led VERDE | 10 | 220 Ω in serie, catodo a GND |
| A0 | A0 | scollegato: seme per `randomSeed()` |

Per dettagli sulle macchine a stati finiti (o FSM) vedi [FSM](/indexstatifiniti.md) e [Linee guida FSM](/statifinitisviluppo.md)

## **Analisi**

Prima di tutto, identifico gli stati presenti nel programma (stato iniziale `ATTESA`):
1. ATTESA - gioco a riposo, led giallo lampeggiante lento
2. SELEZIONE - led giallo fisso, si contano i clic che scelgono le manche
3. PREPARAZIONE - led rosso fisso per un tempo casuale fra 2 e 5 s
4. VIA - led verde fisso, cronometro in corso
5. FINE - segnalazione dell'esito della manche per 3 s

Lo stato FINE ha due **proprietà**: `esito ∈ {VALIDO, FALSA_PARTENZA, TROPPO_LENTO}` e `nuovoRecord ∈ {vero, falso}`. Tutte le combinazioni rispondono agli stessi ingressi nello stesso modo e cambiano solo i led che lampeggiano: modellarle come stati separati porterebbe a un'esplosione combinatoria degli stati.

SELEZIONE invece è uno stato a parte: il giallo è fisso, un rilascio aggiunge un clic invece di iniziarne una nuova sequenza, e c'è un timer (la pausa `TCLICK`) che in ATTESA non esiste.

Gli input del sistema sono:

| Ingresso | Come si rileva | Dove ha effetto |
| --- | --- | --- |
| rilascio breve | `rilascio && durata < TLUNGA` (1 s) | ATTESA, SELEZIONE, PREPARAZIONE, VIA |
| rilascio dopo pressione lunga | `rilascio && durata >= TLUNGA` | ATTESA |
| pausa fra i clic | `!pressioneIniziata && millis() - inizioStato > TCLICK` (400 ms) | SELEZIONE |
| fine del rosso | `!pressioneIniziata && millis() - inizioStato >= durataRosso` (2-5 s) | PREPARAZIONE |
| troppo lento | `!pressioneIniziata && millis() - inizioStato >= 2000` | VIA |
| fine segnalazione | `millis() - inizioStato >= 3000` | FINE |
| contatore manche | `mancheIniziate < mancheTotali` oppure `>=` | FINE |

Note sugli ingressi:
- in SELEZIONE, PREPARAZIONE e VIA ogni rilascio conta, breve o lungo: la distinzione serve solo in ATTESA;
- il contatore delle manche è un ingresso a due valori, come nella [palestra per cani](palestracani.md);
- **il pulsante premuto ferma i timeout**: chi preme col rosso e tiene premuto oltre la fine del rosso resta in PREPARAZIONE, e al rilascio è falsa partenza; chi preme col verde a 1,9 s e rilascia a 2,3 s fa una manche valida da 1900 ms;
- l'evento della FSM è il rilascio confermato, che arriva almeno 50 ms dopo il rilascio vero, ma il **tempo di reazione** si calcola dall'istante della pressione: `inizioPressione - inizioStato`, dove `inizioStato` è l'istante in cui si è acceso il verde.

### **TABELLA DI TRANSIZIONE**

Ecco la tabella di transizione di Mealy:

| Stato attuale | Input | Stato prossimo | Output / azioni |
| --- | --- | --- | --- |
| ATTESA | nessun ingresso | ATTESA | giallo lampeggia (0,5 s) |
| ATTESA | rilascio dopo pressione lunga | ATTESA | `record = NESSUN_RECORD`; stampa "Record azzerato" |
| ATTESA | rilascio breve | SELEZIONE | giallo fisso; `clic = 1`; `inizioStato = millis()` |
| SELEZIONE | rilascio | SELEZIONE | `clic++` (massimo 3); `inizioStato = millis()` |
| SELEZIONE | pausa > 400 ms, P non premuto | PREPARAZIONE | `mancheTotali = clic`; azzera `mancheIniziate`, `valide`, `somma`; rosso acceso; `durataRosso` casuale; `mancheIniziate++`; `inizioStato = millis()` |
| PREPARAZIONE | rilascio | FINE | led spenti; `esito = FALSA_PARTENZA`, `nuovoRecord = false`; `inizioStato`, `tBlink = millis()` |
| PREPARAZIONE | fine del rosso, P non premuto | VIA | rosso spento, verde acceso; `inizioStato = millis()` (parte il cronometro) |
| VIA | rilascio | FINE | `tempoReazione = inizioPressione - inizioStato`; `valide++`, `somma +=`; aggiorna `record` e `nuovoRecord`; led spenti; `esito = VALIDO`; stampa il tempo |
| VIA | 2 s senza pressione | FINE | led spenti; `esito = TROPPO_LENTO`, `nuovoRecord = false`; `inizioStato`, `tBlink = millis()` |
| FINE | nessun ingresso | FINE | lampeggio veloce (0,1 s): verde (+ giallo se `nuovoRecord`) se `VALIDO`, altrimenti rosso |
| FINE | 3 s e `mancheIniziate < mancheTotali` | PREPARAZIONE | led spenti, rosso acceso; nuova `durataRosso`; `mancheIniziate++`; `inizioStato = millis()` |
| FINE | 3 s e `mancheIniziate >= mancheTotali` | ATTESA | led spenti; stampa la media `somma / valide` (o "Nessuna manche valida") |

I rilasci in FINE non compaiono perché non hanno effetto: in quello stato il codice non guarda la variabile `rilascio`.

### **DIAGRAMMA DI MEALY DELLE TRANSIZIONI**

```mermaid
%%{init: {'theme': 'default', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryTextColor': '#000000', 'primaryBorderColor': '#000000', 'lineColor': '#000000', 'secondaryColor': '#f4f4f4', 'tertiaryColor': '#ffffff' }}}%%
stateDiagram-v2
    [*] --> ATTESA
    ATTESA --> ATTESA : nessun ingresso / giallo lampeggia
    ATTESA --> ATTESA : rilascio lungo / azzera record
    ATTESA --> SELEZIONE : rilascio breve / giallo fisso, clic = 1
    SELEZIONE --> SELEZIONE : rilascio / clic++
    SELEZIONE --> PREPARAZIONE : pausa > 400 ms, P non premuto / manche = clic, rosso acceso
    PREPARAZIONE --> VIA : fine rosso, P non premuto / verde acceso
    PREPARAZIONE --> FINE : rilascio / esito = FALSA_PARTENZA
    VIA --> FINE : rilascio / stampa tempo, esito = VALIDO
    VIA --> FINE : 2 s, P non premuto / esito = TROPPO_LENTO
    FINE --> FINE : nessun ingresso / lampeggio secondo esito
    FINE --> PREPARAZIONE : 3 s, manche < totali / rosso acceso
    FINE --> ATTESA : 3 s, manche finite / stampa media

    note right of FINE
        VALIDO -> lampeggia il verde
        (+ giallo se nuovo record)
        altrimenti -> lampeggia il rosso
    end note
```

### **SCELTA DELL'APPROCCIO: PRIMA GLI STATI**

Si usa uno `switch` sugli stati con, dentro ogni `case`, un `if ... else if` sugli ingressi attivi. Il pulsante è un compito separato, eseguito una volta all'inizio del `loop()`, che produce l'evento `rilascio` per la FSM.

- **Clusterizzazione:** ogni stato ha al massimo 3 ingressi attivi e ciascun timer vale in un solo stato: gli ingressi si addensano sugli stati.
- **Complessità:** lo stesso rilascio ha quattro significati diversi a seconda dello stato (inizio selezione, clic in più, falsa partenza, risposta valida).
- **Regola semplificativa:** non si applica, perché il rilascio porta a stati diversi a seconda dello stato di partenza.

### **CODICE ARDUINO**

```C++
/*
 GIOCO DEI RIFLESSI ("SEMAFORO VELOCE")
 - a riposo il led GIALLO lampeggia lentamente.
 - una PRESSIONE LUNGA (1 s o piu') a riposo azzera il record.
 - 1, 2 o 3 CLIC ravvicinati a riposo scelgono il numero di manche della partita;
   mentre si contano i clic il giallo e' acceso fisso. La partita parte 400 ms dopo l'ultimo clic.
 - in ogni manche si accende il ROSSO fisso per un tempo casuale fra 2 e 5 s, poi il VERDE:
   da quel momento parte il cronometro.
 - premere P col verde: il tempo di reazione (misurato all'istante della pressione) va sul seriale
   e il verde lampeggia velocemente per 3 s; se e' il nuovo record lampeggia insieme al giallo.
 - premere P col rosso e' FALSA PARTENZA, non premere entro 2 s e' TROPPO LENTO:
   in entrambi i casi il rosso lampeggia velocemente per 3 s.
 - finita l'ultima manche si stampa la media dei tempi validi e si torna a riposo.
*/

// ----- collegamenti -----
const byte pulsante = 2;     // pulsante P (pull-down esterno: premuto = HIGH)
const byte led_rosso = 12;
const byte led_giallo = 11;
const byte led_verde = 10;

// ----- costanti di tempo (ms) -----
const unsigned long TDEB = 50;             // livello basso che conferma il rilascio
const unsigned long TLUNGA = 1000;         // soglia fra pressione breve e lunga
const unsigned long TCLICK = 400;          // pausa che chiude la sequenza di clic
const unsigned long T_MIN_ROSSO = 2000;
const unsigned long T_MAX_ROSSO = 5000;
const unsigned long T_MAX_REAZIONE = 2000; // oltre: troppo lento
const unsigned long T_FINE = 3000;         // durata della segnalazione dell'esito
const unsigned long T_BLINK_LENTO = 500;
const unsigned long T_BLINK_VELOCE = 100;
const unsigned long NESSUN_RECORD = 999999;

// ----- stati -----
enum Stati {
  ATTESA,        // giallo lampeggiante, si aspetta un giocatore
  SELEZIONE,     // giallo fisso, si contano i clic (= numero di manche)
  PREPARAZIONE,  // rosso fisso per un tempo casuale
  VIA,           // verde fisso, cronometro in corso
  FINE           // segnalazione dell'esito della manche per 3 s
};

// ----- proprieta' dello stato FINE -----
enum Esiti { VALIDO, FALSA_PARTENZA, TROPPO_LENTO };

byte stato;
byte esito;                   // proprieta' di FINE
bool nuovoRecord = false;     // proprieta' di FINE
byte clic = 0;                // clic contati in SELEZIONE
byte mancheTotali = 0;        // manche scelte (1..3)
byte mancheIniziate = 0;      // contatore delle manche: ingresso della FSM
byte valide = 0;              // manche con tempo valido
unsigned long somma = 0;      // somma dei tempi validi, per la media
unsigned long record = NESSUN_RECORD;
unsigned long durataRosso;
unsigned long tempoReazione;

// ----- timer con millis() -----
unsigned long inizioStato = 0;  // istante di ingresso nello stato corrente
unsigned long tBlink = 0;       // istante dell'ultimo cambio di un led lampeggiante

// ----- pulsante: millis(), pressione subito e rilascio confermato -----
bool pressioneIniziata = false;     // pressione iniziata, fine non ancora confermata
unsigned long finePressione = 0;    // ultima lettura "premuto"
unsigned long inizioPressione = 0;  // istante della pressione
unsigned long durata = 0;           // durata dell'ultima pressione rilasciata

// Compito del pulsante: restituisce true una sola volta, al rilascio confermato.
// Non blocca mai il loop(). Al rilascio "durata" vale finePressione - inizioPressione.
bool rilascioP() {
  if (digitalRead(pulsante) == HIGH) {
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

void spegniTutto() {
  digitalWrite(led_rosso, LOW);
  digitalWrite(led_giallo, LOW);
  digitalWrite(led_verde, LOW);
}

// azioni comuni alle due transizioni che entrano in PREPARAZIONE
void avviaManche() {
  spegniTutto();
  digitalWrite(led_rosso, HIGH);
  durataRosso = random(T_MIN_ROSSO, T_MAX_ROSSO + 1);
  mancheIniziate++;
  inizioStato = millis();
  Serial.print("PREPARAZIONE manche ");
  Serial.print(mancheIniziate);
  Serial.print(" di ");
  Serial.println(mancheTotali);
}

// azioni comuni alle tre transizioni che entrano in FINE
void vaiAFine(byte e) {
  spegniTutto();
  esito = e;
  inizioStato = millis();
  tBlink = millis();
  stato = FINE;
}

void setup() {
  pinMode(pulsante, INPUT);
  pinMode(led_rosso, OUTPUT);
  pinMode(led_giallo, OUTPUT);
  pinMode(led_verde, OUTPUT);
  Serial.begin(115200);
  randomSeed(analogRead(A0));  // pin A0 scollegato: valore "casuale"
  spegniTutto();
  tBlink = millis();
  stato = ATTESA;
  Serial.println("ATTESA: 1, 2 o 3 clic per scegliere le manche, pressione lunga azzera il record");
}

void loop() {
  bool rilascio = rilascioP();      // compito 1: il pulsante, letto una volta per giro

  switch (stato) {                  // compito 2: la FSM

    case ATTESA:
      // P rilasciato dopo una pressione lunga -> ATTESA (azzera il record)
      if (rilascio && durata >= TLUNGA) {
        record = NESSUN_RECORD;
        Serial.println("Record azzerato");
      }
      // P rilasciato dopo una pressione breve -> SELEZIONE (primo clic)
      else if (rilascio) {
        digitalWrite(led_giallo, HIGH);
        clic = 1;
        inizioStato = millis();
        stato = SELEZIONE;
        Serial.println("SELEZIONE: clic 1");
      }
      // nessun ingresso: giallo lampeggiante
      else if (millis() - tBlink >= T_BLINK_LENTO) {
        tBlink = millis();
        blink(led_giallo);
      }
      break;

    case SELEZIONE:
      // P rilasciato -> SELEZIONE (un clic in piu', la pausa riparte)
      if (rilascio) {
        if (clic < 3) clic++;
        inizioStato = millis();
        Serial.print("SELEZIONE: clic ");
        Serial.println(clic);
      }
      // pausa di TCLICK senza clic (e pulsante non premuto) -> PREPARAZIONE
      else if (!pressioneIniziata && millis() - inizioStato > TCLICK) {
        mancheTotali = clic;
        mancheIniziate = 0;
        valide = 0;
        somma = 0;
        avviaManche();
        stato = PREPARAZIONE;
      }
      break;

    case PREPARAZIONE:
      // P rilasciato -> FINE (falsa partenza)
      if (rilascio) {
        nuovoRecord = false;
        vaiAFine(FALSA_PARTENZA);
        Serial.println("FINE: falsa partenza!");
      }
      // timer scaduto (e pulsante non premuto) -> VIA
      // se P e' gia' premuto col rosso si aspetta il rilascio: sara' falsa partenza
      else if (!pressioneIniziata && millis() - inizioStato >= durataRosso) {
        digitalWrite(led_rosso, LOW);
        digitalWrite(led_verde, HIGH);
        inizioStato = millis();        // parte il cronometro: e' anche l'istante del verde
        stato = VIA;
        Serial.println("VIA!");
      }
      break;

    case VIA:
      // P rilasciato -> FINE (tempo valido)
      if (rilascio) {
        tempoReazione = inizioPressione - inizioStato; // conta l'istante della PRESSIONE
        valide++;
        somma += tempoReazione;
        nuovoRecord = (tempoReazione < record);
        if (nuovoRecord) record = tempoReazione;
        vaiAFine(VALIDO);
        Serial.print("FINE: tempo di reazione = ");
        Serial.print(tempoReazione);
        Serial.println(nuovoRecord ? " ms  NUOVO RECORD" : " ms");
      }
      // timer scaduto (e pulsante non premuto) -> FINE (troppo lento)
      else if (!pressioneIniziata && millis() - inizioStato >= T_MAX_REAZIONE) {
        nuovoRecord = false;
        vaiAFine(TROPPO_LENTO);
        Serial.println("FINE: troppo lento!");
      }
      break;

    case FINE:
      // timer scaduto e manche ancora da giocare -> PREPARAZIONE
      if (millis() - inizioStato >= T_FINE && mancheIniziate < mancheTotali) {
        avviaManche();
        stato = PREPARAZIONE;
      }
      // timer scaduto e manche finite -> ATTESA (media dei tempi validi)
      else if (millis() - inizioStato >= T_FINE) {
        spegniTutto();
        if (valide > 0) {
          Serial.print("Media: ");
          Serial.print(somma / valide);
          Serial.print(" ms su ");
          Serial.print(valide);
          Serial.println(" manche valide");
        } else {
          Serial.println("Nessuna manche valida");
        }
        tBlink = millis();
        stato = ATTESA;
        Serial.println("ATTESA");
      }
      // nessun ingresso: lampeggio veloce secondo le proprieta' esito e nuovoRecord
      else if (millis() - tBlink >= T_BLINK_VELOCE) {
        tBlink = millis();
        if (esito == VALIDO) {
          blink(led_verde);
          if (nuovoRecord) blink(led_giallo);  // partono spenti: lampeggiano insieme
        } else {
          blink(led_rosso);
        }
      }
      break;
  }
}
```

Il circuito per la simulazione su Wokwi è nel file `diagram.json` (Arduino Uno, pulsante con pull-down sul pin 2, led sui pin 12, 11, 10).

### **COLLAUDO**

| Prova | Azione | Comportamento atteso |
| --- | --- | --- |
| 3 clic | 3 pressioni brevi ravvicinate in ATTESA | SELEZIONE: clic 1, 2, 3; partita da 3 manche |
| Partita valida | P 250 ms dopo il verde | tempo 250 ms, nuovo record: verde e giallo lampeggiano |
| Falsa partenza | P col rosso acceso | rosso lampeggia 3 s, poi manche successiva |
| Media | 3 manche, di cui 2 valide (250 e 200 ms) | "Media: 225 ms su 2 manche valide" |
| Pressione lunga | P tenuto 1,5 s in ATTESA | "Record azzerato", si resta in ATTESA |
| Troppo lento | 1 clic, poi nessuna pressione | dopo 2 s di verde: rosso lampeggia; "Nessuna manche valida" |
| Premuto oltre il rosso | P premuto poco prima della fine del rosso e tenuto | il verde non si accende; al rilascio falsa partenza |
| Premuto oltre i 2 s | P premuto a 1,9 s dal verde, rilasciato a 2,3 s | manche valida con 1900 ms |

### **ERRORI TIPICI**

- `delay(durataRosso)` in PREPARAZIONE: il programma si blocca e non può rilevare la falsa partenza.
- `digitalRead(pulsante)` dentro gli stati: un solo clic fa attraversare più stati alla FSM (vedi *Ingressi sui fronti* nelle [Linee guida FSM](statifinitisviluppo.md)).
- Tempo di reazione misurato al rilascio: include la durata della pressione e i 50 ms di conferma.
- Durata con `millis() - inizioPressione` invece di `finePressione - inizioPressione`: risulta 50 ms più lunga.
- Timeout senza `!pressioneIniziata`: il verde si accende mentre il giocatore tiene premuto e il tempo di reazione risulta "negativo" (un numero enorme, perché `unsigned long`).
- `inizioStato` non aggiornato a una transizione: il nuovo stato eredita il tempo del precedente e scade subito.
- `if` in cascata invece di `else if`: nello stesso giro di `loop()` possono scattare due transizioni.

>[Torna all'indice generale](/indexstatifiniti.md)
