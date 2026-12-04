>[Torna all'indice](indexpulsanti.md)

# Esercizi su pressioni brevi, pressioni lunghe e conteggio dei clic: consegne e soluzioni

Quattro esercizi da realizzare in Tinkercad con Arduino Uno R3. Gli argomenti sono quelli di
[pressioni-lunghe-conteggio.md](pressioni-lunghe-conteggio.md): la durata di una pressione, la
pressione lunga riconosciuta mentre il pulsante è premuto e il conteggio temporizzato dei clic.
In tutti il pulsante si gestisce con la versione 1 di [pulsanti-rilascio.md](pulsanti-rilascio.md)
(variabili `pressioneIniziata` e `finePressione`).

| Esercizio | Argomento | Soluzione |
| --- | --- | --- |
| [1. Interruttore della luce e della ventola del bagno](#esercizio-1-interruttore-della-luce-e-della-ventola-del-bagno) | pressione breve al rilascio, pressione lunga mentre il pulsante è premuto | [soluzione](#soluzione-dellesercizio-1) |
| [2. Selettore del programma a clic](#esercizio-2-selettore-del-programma-a-clic) | conteggio temporizzato dei clic, annullamento con pressione lunga | [soluzione](#soluzione-dellesercizio-2) |
| [3. Selettore ciclico del programma con annullamento](#esercizio-3-selettore-ciclico-del-programma-con-annullamento) | pressione breve e lunga al rilascio, lampeggio di N lampi | [soluzione](#soluzione-dellesercizio-3) |
| [4. Serratura a combinazione con un solo pulsante](#esercizio-4-serratura-a-combinazione-con-un-solo-pulsante) | conteggio dei clic per più cifre, scadenza, blocco | [soluzione](#soluzione-dellesercizio-4) |

## Esercizio 1: interruttore della luce e della ventola del bagno

Molti bagni hanno un solo pulsante per due cose: un clic accende o spegne la luce, tenendolo premuto
si avvia la ventola per qualche minuto. Realizzate questo interruttore, con tempi ridotti per la
simulazione.

**Obiettivo**

Distinguere una pressione breve da una lunga, riconoscendo quella lunga **mentre il pulsante è ancora
premuto**: chi preme vede subito quando può lasciare. Nello stesso `loop()` girano anche il timer della
ventola e il pulsante, senza bloccarsi a vicenda.

**Circuito in Tinkercad** (Arduino Uno R3)

| Componente | Collegamento | A cosa serve |
| --- | --- | --- |
| Pulsante | tra il pin 2 e 5V | premuto porta il pin 2 a HIGH |
| Resistenza 10 kΩ | tra il pin 2 e GND | pull-down: a riposo il pin 2 legge LOW |
| LED giallo | pin 12, con resistenza da 220 Ω | la luce |
| LED blu | pin 11, con resistenza da 220 Ω | la ventola |

Nell'editor del codice scegliete la modalità Testo.

**Requisiti**

1. All'accensione luce e ventola sono spente.
2. Pressione **breve** (meno di 1 s): al **rilascio** la luce cambia stato (toggle).
3. Pressione **lunga**: appena il pulsante è premuto da 1 s, **senza aspettare il rilascio**, la ventola
   si accende per 10 s. La luce non cambia, né in quel momento né al rilascio.
4. Una nuova pressione lunga mentre la ventola gira fa ripartire i 10 s.
5. Dopo 10 s la ventola si spegne da sola.
6. Ogni pressione produce una sola azione, anche se il contatto rimbalza o ha un buco di pochi ms.
7. Il pulsante risponde sempre, anche mentre la ventola gira.

**Vincoli sul codice**

- Nessun `delay()`; tutte le differenze di tempo come `millis() - t > durata`, con variabili
  `unsigned long`.
- Il pulsante usa la versione 1 di `pulsanti-rilascio.md`: `pressioneIniziata` e `finePressione`.
- `doOnRise()` salva l'istante in `inizioPressione` e mette a `false` una variabile `lunga`.
- La pressione lunga si riconosce in un compito separato del `loop()`, con la condizione
  `pressioneIniziata && finePressione - inizioPressione >= TLUNGA`; lì, **una volta sola** per pressione,
  si accende la ventola e si mette `lunga = true`.
- `doOnFall()` fa il toggle della luce solo se `lunga` è falsa.
- Costanti: `TLUNGA = 1000`, `TVENTOLA = 10000`.
- `loop()` con tre compiti separati: pulsante, pressione lunga, timer della ventola.

**Come provarlo**

- [ ] Clic breve: la luce si accende al rilascio; secondo clic: si spegne.
- [ ] Tenete premuto: dopo 1 s il LED blu si accende mentre tenete ancora premuto; al rilascio la luce
      non cambia.
- [ ] Tenete premuto 4 s: la ventola si accende una sola volta, a 1 s, e i 10 s contano da lì.
- [ ] Pressione lunga a ventola accesa: la ventola resta accesa altri 10 s.
- [ ] Mentre la ventola gira, clic brevi: la luce si accende e si spegne normalmente.

**Cosa consegnare**

1. Il link al progetto Tinkercad, condiviso in sola lettura.
2. Il codice completo, con un commento su ogni riga che riguarda i tempi.
3. Le risposte alle domande.

**Domande**

1. Perché la pressione lunga si riconosce con `finePressione - inizioPressione` e non con
   `millis() - inizioPressione`? Pensate a una pressione di 980 ms: che cosa succede nei 50 ms in cui il
   debounce aspetta di confermare il rilascio?
2. A che cosa serve la variabile `lunga`? Che cosa farebbe il programma senza di essa, al rilascio di una
   pressione lunga? E mentre il pulsante resta premuto dopo la soglia?
3. Perché la luce cambia al rilascio e non alla pressione, in `doOnRise()`?
4. Uno spike di 2 ms sul pin 2, a pulsante rilasciato: che effetto ha con la versione 1? Quale tecnica di
   `pulsanti-rilascio.md` lo eviterebbe, e che cosa cambierebbe nella misura della durata?

### Soluzione dell'esercizio 1

```cpp
const byte P1      = 2;              // pulsante, pull-down: premuto = HIGH
const byte LUCE    = 12;             // LED giallo
const byte VENTOLA = 11;             // LED blu
const unsigned long TDEB     = 50;     // ms senza "premuto" per confermare il rilascio
const unsigned long TLUNGA   = 1000;   // soglia della pressione lunga
const unsigned long TVENTOLA = 10000;  // durata della ventola

bool pressioneIniziata = false;      // pressione iniziata, fine non ancora confermata
unsigned long finePressione = 0;     // ultima lettura "premuto": la fine, per ora
unsigned long inizioPressione = 0;   // prima lettura "premuto" della pressione
bool lunga = false;                  // questa pressione è già diventata lunga?
bool luce = false;                   // stato della luce
bool ventola = false;                // la ventola gira?
unsigned long tVentola = 0;          // istante in cui la ventola è partita

void doOnRise() {
  // PRESSIONE: si ricorda quando è cominciata; per ora non è lunga
  inizioPressione = millis();
  lunga = false;
}

void doOnFall() {
  // RILASCIO: toggle della luce solo se la pressione era breve
  if (!lunga) {
    luce = !luce;
    digitalWrite(LUCE, luce);
  }
}

void setup() {
  pinMode(P1, INPUT);                // pull-down esterno da 10 kOhm
  pinMode(LUCE, OUTPUT);
  pinMode(VENTOLA, OUTPUT);
}

void loop() {
  // --- compito 1: il pulsante (versione 1)
  if (digitalRead(P1) == HIGH) {
    if (!pressioneIniziata) {        // nuova pressione
      pressioneIniziata = true;
      doOnRise();
    }
    finePressione = millis();        // la pressione finisce, per ora, qui
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;       // 50 ms senza "premuto": fine confermata
    doOnFall();
  }

  // --- compito 2: la pressione lunga, con il pulsante ancora premuto
  if (pressioneIniziata && !lunga && finePressione - inizioPressione >= TLUNGA) {
    lunga = true;                    // una volta sola per pressione
    ventola = true;
    tVentola = millis();             // i 10 s contano da qui
    digitalWrite(VENTOLA, HIGH);
  }

  // --- compito 3: il timer della ventola
  if (ventola && millis() - tVentola > TVENTOLA) {
    ventola = false;                 // passati 10 s: si spegne da sola
    digitalWrite(VENTOLA, LOW);
  }
}
```

**Risposte alle domande**

1. Dopo il rilascio il debounce aspetta 50 ms prima di confermarlo: in quei 50 ms `pressioneIniziata`
   è ancora vera e `millis()` continua ad avanzare, mentre `finePressione` resta ferma all'ultima
   lettura "premuto". Con `millis() - inizioPressione` una pressione di 980 ms arriverebbe a 1000 ms
   20 ms dopo il rilascio: la ventola partirebbe e la luce non cambierebbe, con il pulsante già
   lasciato. Con `finePressione - inizioPressione` la durata si ferma a 980 ms e la pressione resta
   breve (verificato in simulazione: la luce cambia, la ventola resta spenta).
2. `lunga` serve a due cose. Fa partire la ventola **una volta sola**: senza, dopo la soglia la
   condizione resterebbe vera a ogni giro, `tVentola` verrebbe riscritto di continuo e i 10 s
   conterebbero dal rilascio invece che dal secondo 1. E dice a `doOnFall()` che quella pressione non
   era un clic: senza, al rilascio di una pressione lunga la luce cambierebbe anche lei.
3. Alla pressione il programma non sa ancora se sarà breve o lunga: un toggle in `doOnRise()` farebbe
   cambiare la luce anche quando si voleva solo la ventola. Il gesto è chiaro solo al rilascio, o al
   superamento della soglia.
4. La versione 1 prende lo spike per una pressione (`doOnRise()`) e, 50 ms dopo, per un rilascio: la
   durata è di pochi ms, quindi è un clic breve e la luce cambia da sola. Lo eviterebbe la versione a
   livello stabile con `changed()` (sezione 3 di `pulsanti-rilascio.md`), che conferma anche la
   pressione. La durata misurata non cambierebbe: pressione e rilascio arrivano tutti e due 50 ms dopo
   quelli veri, e la differenza resta quella vera. Le pressioni più corte di 50 ms verrebbero ignorate.

**Verifica in simulazione**

Clic breve: luce accesa al rilascio. Pressione tenuta 4 s: ventola spenta a 0,9 s, accesa a 1,1 s
mentre il pulsante è ancora premuto, luce invariata al rilascio, ventola spenta 10 s dopo il secondo 1.
Seconda pressione lunga a ventola accesa: i 10 s ripartono. Clic brevi a ventola accesa: la luce
cambia, la ventola continua. 200 clic con rimbalzi e un buco di 3 ms: 200 cambi della luce.

## Esercizio 2: selettore del programma a clic

Una piccola lavatrice ha un solo pulsante: il numero di clic sceglie il programma, una pressione lunga
annulla. Realizzate il selettore.

**Obiettivo**

Contare i clic che arrivano vicini e decidere solo quando la sequenza è finita, cioè dopo una pausa
`TCLICK` senza clic. La conferma del programma si dà con un LED che lampeggia tante volte quanti sono i
clic, senza bloccare il pulsante.

**Circuito in Tinkercad** (Arduino Uno R3)

| Componente | Collegamento | A cosa serve |
| --- | --- | --- |
| Pulsante | tra il pin 2 e 5V | premuto porta il pin 2 a HIGH |
| Resistenza 10 kΩ | tra il pin 2 e GND | pull-down |
| LED verde | pin 12, con resistenza da 220 Ω | conferma del programma |
| LED rosso | pin 11, con resistenza da 220 Ω | errore o annullamento |

Il Monitor seriale va aperto a 9600 baud.

**Requisiti**

1. I clic si contano finché tra un rilascio e la pressione successiva passano meno di `TCLICK` = 400 ms.
2. Quando la sequenza è finita (400 ms senza clic):
    - da 1 a 3 clic: si stampa `Programma N` e il LED verde lampeggia N volte (200 ms acceso, 200 ms
      spento);
    - 4 clic o più: si stampa `Errore` e il LED rosso resta acceso 1 s.
3. Una pressione **lunga** (1 s o più, decisa al rilascio) annulla la sequenza in corso: si stampa
   `Annullato`, il conteggio torna a zero e il LED rosso resta acceso 1 s. La pressione lunga non conta
   come clic.
4. Ogni pressione conta una sola volta, anche se il contatto rimbalza.
5. Il pulsante risponde sempre: i clic fatti mentre un LED lampeggia o è acceso iniziano una nuova
   sequenza.

**Vincoli sul codice**

- Nessun `delay()`; differenze di tempo come `millis() - t > durata`, variabili `unsigned long`.
- Il pulsante usa la versione 1 di `pulsanti-rilascio.md` (`pressioneIniziata`, `finePressione`).
- `doOnRise()` salva `inizioPressione`. `doOnFall()` calcola la durata con
  `finePressione - inizioPressione`: se è lunga annulla, altrimenti aumenta `clic` e salva l'istante del
  rilascio in `tRil`.
- La fine della sequenza si controlla in un compito separato del `loop()`, con la condizione
  `clic > 0 && !pressioneIniziata && millis() - tRil > TCLICK`.
- Il lampeggio di conferma è un compito separato: una variabile conta i lampi che restano, un'altra
  l'istante dell'ultimo cambio del LED.

**Come provarlo**

- [ ] Un clic: dopo circa mezzo secondo compare `Programma 1` e il verde lampeggia una volta.
- [ ] Due e tre clic rapidi: `Programma 2`, `Programma 3`, con 2 e 3 lampi.
- [ ] Cinque clic: `Errore`, rosso acceso 1 s.
- [ ] Due clic e poi una pressione di 2 s: `Annullato`, nessun programma.
- [ ] Due clic separati da 1 s: due volte `Programma 1`.
- [ ] Mentre il verde lampeggia, due clic: alla fine compare `Programma 2`.

**Cosa consegnare**

1. Il link al progetto Tinkercad, condiviso in sola lettura.
2. Il codice completo, con un commento su ogni riga che riguarda i tempi.
3. Le risposte alle domande.

**Domande**

1. Dopo un clic singolo il programma viene confermato solo `TCLICK` ms più tardi. Perché il programma non
   può saperlo prima? In quale altro dispositivo che usate ogni giorno succede la stessa cosa?
2. A che cosa serve `!pressioneIniziata` nella condizione di fine sequenza? Fate un esempio in cui, senza,
   la sequenza verrebbe chiusa troppo presto.
3. Che cosa succederebbe con `TCLICK` = 150 ms? E con `TCLICK` = 1500 ms?
4. Uno spike di 2 ms a pulsante rilasciato, 100 ms dopo un clic: come cambia il risultato? Quale tecnica
   di debounce lo eviterebbe?

### Soluzione dell'esercizio 2

```cpp
const byte P1        = 2;            // pulsante, pull-down: premuto = HIGH
const byte LED_VERDE = 12;           // conferma del programma
const byte LED_ROSSO = 11;           // errore o annullamento
const unsigned long TDEB   = 50;     // ms senza "premuto" per confermare il rilascio
const unsigned long TLUNGA = 1000;   // da qui la pressione annulla
const unsigned long TCLICK = 400;    // pausa che chiude la sequenza di clic
const unsigned long TLAMPO = 200;    // mezzo periodo del lampeggio di conferma
const unsigned long TROSSO = 1000;   // durata del LED rosso

bool pressioneIniziata = false;      // pressione iniziata, fine non ancora confermata
unsigned long finePressione = 0;     // ultima lettura "premuto": la fine, per ora
unsigned long inizioPressione = 0;   // prima lettura "premuto" della pressione
byte clic = 0;                       // clic della sequenza in corso
unsigned long tRil = 0;              // istante dell'ultimo rilascio
byte cambi = 0;                      // cambi del LED verde che restano (2 per lampo)
bool verdeAcceso = false;
unsigned long tLampo = 0;            // ultimo cambio del LED verde
bool rosso = false;
unsigned long tRosso = 0;            // istante di accensione del LED rosso

void accendiRosso() {
  rosso = true;
  tRosso = millis();                 // il secondo di rosso conta da qui
  digitalWrite(LED_ROSSO, HIGH);
}

void doOnRise() {
  // PRESSIONE: si ricorda quando è cominciata
  inizioPressione = millis();
}

void doOnFall() {
  // RILASCIO: lunga = annulla, breve = un clic in più
  unsigned long durata = finePressione - inizioPressione;
  if (durata >= TLUNGA) {
    clic = 0;
    Serial.println("Annullato");
    accendiRosso();
  } else {
    clic++;
    tRil = millis();                 // la pausa riparte da adesso
  }
}

void comando(byte n) {
  // eseguito UNA volta, a sequenza finita
  if (n <= 3) {
    Serial.print("Programma ");
    Serial.println(n);
    verdeAcceso = true;              // il primo lampo parte subito
    digitalWrite(LED_VERDE, HIGH);
    cambi = 2 * n - 1;               // gli altri cambi del LED
    tLampo = millis();
  } else {
    Serial.println("Errore");
    accendiRosso();
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(P1, INPUT);                // pull-down esterno da 10 kOhm
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_ROSSO, OUTPUT);
}

void loop() {
  // --- compito 1: il pulsante (versione 1)
  if (digitalRead(P1) == HIGH) {
    if (!pressioneIniziata) {
      pressioneIniziata = true;
      doOnRise();
    }
    finePressione = millis();
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;
    doOnFall();
  }

  // --- compito 2: fine della sequenza di clic
  if (clic > 0 && !pressioneIniziata && millis() - tRil > TCLICK) {
    comando(clic);                   // 400 ms senza clic: sequenza finita
    clic = 0;
  }

  // --- compito 3: lampeggio di conferma
  if (cambi > 0 && millis() - tLampo > TLAMPO) {
    tLampo = millis();
    verdeAcceso = !verdeAcceso;
    digitalWrite(LED_VERDE, verdeAcceso);
    cambi--;
  }

  // --- compito 4: LED rosso
  if (rosso && millis() - tRosso > TROSSO) {
    rosso = false;
    digitalWrite(LED_ROSSO, LOW);
  }
}
```

**Risposte alle domande**

1. Dopo un clic il programma non può sapere se ne arriverà un secondo: lo sa solo quando passa
   `TCLICK` senza clic. Succede lo stesso con il doppio clic del mouse (in Esplora file di Windows la
   modifica del nome di un file parte solo dopo il tempo del doppio clic) e con gli auricolari Bluetooth,
   dove un clic mette in pausa e due clic passano al brano successivo.
2. Serve quando il pulsante è di nuovo premuto ma il rilascio precedente è già lontano. Esempio: un clic,
   poi dopo 300 ms una seconda pressione tenuta 200 ms (ancora breve). 400 ms dopo il primo rilascio il
   pulsante è premuto: senza `!pressioneIniziata` la sequenza si chiuderebbe con 1 clic e il secondo
   clic aprirebbe una nuova sequenza, quindi `Programma 1` due volte invece di `Programma 2`. Con la
   condizione il programma aspetta il rilascio, conta il secondo clic e conferma `Programma 2`.
3. Con 150 ms la pausa fra un clic e il successivo, contando anche i 50 ms di conferma del rilascio,
   dovrebbe stare sotto i 100 ms: quasi nessuno ci riesce, e i doppi clic diventerebbero due clic
   singoli. Con 1500 ms anche il programma 1 arriverebbe dopo un secondo e mezzo, e due clic lenti
   voluti come due comandi separati verrebbero contati come un doppio clic.
4. La versione 1 prende lo spike per una pressione e, 50 ms dopo, per un rilascio breve: è un clic in più,
   quindi un clic singolo diventa `Programma 2` (verificato in simulazione). Lo eviterebbe la versione a
   livello stabile con `changed()`, che conferma anche la pressione.

**Verifica in simulazione**

Sequenze di 1, 2 e 3 clic (pressioni di 120 ms, pause di 150 ms): `Programma 1`, `Programma 2`,
`Programma 3`, con 1, 2 e 3 lampi. Cinque clic: `Errore`. Due clic e una pressione di 2 s:
`Annullato`. Due clic separati da 1 s: due volte `Programma 1`. Due clic mentre il verde lampeggia:
`Programma 2`. Uno spike di 2 ms a riposo: `Programma 1`.

## Esercizio 3: selettore ciclico del programma con annullamento

Un elettrodomestico ha un solo pulsante per scegliere il programma: ogni clic passa al programma successivo, e un LED lampeggia tante volte quanto vale il numero del programma scelto. Tenendo premuto a lungo si annulla la scelta. Realizzate il selettore.

**Obiettivo**

Distinguere una pressione breve da una lunga misurandone la durata, e dare una conferma visiva con un numero variabile di lampi, senza che il lampeggio blocchi il pulsante.

**Circuito in Tinkercad** (Arduino Uno R3)

| Componente | Collegamento | A cosa serve |
| --- | --- | --- |
| Pulsante | tra il pin 2 e 5V | premuto porta il pin 2 a HIGH |
| Resistenza 10 kΩ | tra il pin 2 e GND | pull-down: a riposo il pin 2 legge LOW |
| LED verde | pin 12, con resistenza da 220 Ω | conferma del programma |
| LED rosso | pin 13, con resistenza da 220 Ω | annullamento |

Nell'editor del codice scegliete la modalità Testo. Il Monitor seriale va aperto a 9600 baud.

**Requisiti**

1. All'accensione nessun programma è scelto e i LED sono spenti.
2. Pressione breve (meno di 3 s): al rilascio si passa al programma successivo, in ciclo: 1, 2, 3, poi di nuovo 1. Si stampa `Programma N` e il LED verde lampeggia N volte (500 ms acceso, 500 ms spento), poi resta spento.
3. Pressione lunga (3 s o più): al rilascio si stampa `Annullato`, il LED rosso resta acceso 1 s e la scelta si azzera: il clic successivo sceglie di nuovo il programma 1.
4. Una nuova pressione interrompe subito il lampeggio in corso, e il LED verde si spegne.
5. Ogni pressione produce una sola azione, anche se il contatto rimbalza.
6. Il pulsante risponde sempre, anche mentre i LED lampeggiano o sono accesi.

**Vincoli sul codice**

- Nessun `delay()` (a parte un eventuale `delay(1)` in fondo al `loop()` per il simulatore, da motivare); tutte le differenze di tempo come `millis() - t > durata`, con variabili `unsigned long`.
- Il pulsante usa la versione 1 di [pulsanti-rilascio.md](pulsanti-rilascio.md): `pressioneIniziata` e `finePressione`.
- `doOnRise()` salva l'istante in `inizioPressione` e interrompe il lampeggio.
- `doOnFall()` calcola la durata con `finePressione - inizioPressione` e sceglie fra programma successivo e annullamento. Costanti: `TLUNGO = 3000`, `TBLINK = 500`.
- Il lampeggio è un compito separato del `loop()`: una variabile conta i cambi del LED che restano (2 per ogni lampo), un'altra l'istante dell'ultimo cambio. Il LED verde si spegne solo quando il lampeggio è finito o interrotto, mai in un else della condizione sui 500 ms.
- Lo spegnimento del LED rosso dopo 1 s è un altro compito separato.

**Come provarlo**

- [ ] Un clic: `Programma 1` e un lampo verde.
- [ ] Altri tre clic, distanziati: `Programma 2`, `Programma 3`, `Programma 1`, con 2, 3 e 1 lampi.
- [ ] Pressione di 3,5 s: `Annullato`, rosso acceso 1 s; il clic dopo dà di nuovo `Programma 1`.
- [ ] Pressione di 2,9 s: è ancora breve, il programma avanza.
- [ ] Due clic ravvicinati: il lampeggio del primo si interrompe, quello del secondo parte intero.
- [ ] Tenete premuto durante un lampeggio: il LED verde si spegne subito.

**Cosa consegnare**

1. Il link al progetto Tinkercad, condiviso in sola lettura.
2. Il codice completo, con un commento su ogni riga che riguarda i tempi.
3. Le risposte alle domande.

**Domande**

1. Quanti cambi di stato del LED servono per N lampi? Che cosa si vede se il contatore dei cambi parte da N invece che da 2N?
2. Perché il LED verde va spento solo quando il lampeggio è finito o interrotto, e non in un else della condizione `millis() - t > TBLINK`? Che cosa si vedrebbe?
3. Perché la durata si calcola con `finePressione - inizioPressione` e non con `millis() - inizioPressione`? Di quanto sbaglierebbe la seconda formula?
4. Perché il lampeggio si interrompe in `doOnRise()` e non in `doOnFall()`?
5. Uno spike di 2 ms sul pin 2, a pulsante rilasciato: che effetto ha sul programma scelto?

### Soluzione dell'esercizio 3

```cpp
/*
Selettore ciclico del programma con annullamento.
Un clic (pressione più breve di 3 s) passa al programma successivo: 1, 2, 3, poi di nuovo 1.
Il LED verde (led2) lampeggia tante volte quanto vale il programma scelto.
Una pressione di 3 s o più annulla: il LED rosso (led1) resta acceso 1 s e si riparte dal programma 1.
Una nuova pressione interrompe il lampeggio in corso.
*/
const byte led1 = 13;                  // LED rosso: annullamento
const byte led2 = 12;                  // LED verde: conferma del programma
const byte p1 = 2;                     // pulsante in pull-down: premuto = HIGH
const byte NPROGRAMMI = 3;
const unsigned long TDEB = 50;         // ms senza "premuto" per confermare il rilascio
const unsigned long TBLINK = 500;      // mezzo periodo del lampeggio
const unsigned long TLUNGO = 3000;     // da qui la pressione annulla
const unsigned long TROSSO = 1000;     // durata del LED rosso
byte count = 0;                        // cambi del LED verde che restano (2 per lampo)
byte programma = NPROGRAMMI - 1;       // indice 0..2; così il primo clic sceglie il programma 1
bool oneshot = false;                  // LED rosso acceso, da spegnere dopo TROSSO
unsigned long elapsed = 0;             // ultimo cambio del LED verde
unsigned long elapsed1 = 0;            // istante di accensione del LED rosso
unsigned long finePressione = 0;       // ultima lettura "premuto": la fine, per ora
unsigned long inizioPressione = 0;     // prima lettura "premuto" della pressione
bool pressioneIniziata = false;        // pressione iniziata, fine non ancora confermata

void doOnRise() {
  // PRESSIONE: si ricorda quando è cominciata e si interrompe il lampeggio
  inizioPressione = millis();
  count = 0;
  digitalWrite(led2, LOW);
}

void doOnFall() {
  // RILASCIO: breve = programma successivo, lunga = annulla
  if (finePressione - inizioPressione < TLUNGO) {
    programma = (programma + 1) % NPROGRAMMI;
    Serial.print("Programma ");
    Serial.println(programma + 1);
    count = 2 * (programma + 1);       // N lampi = 2N cambi del LED
    elapsed = millis() - TBLINK - 1;   // il primo lampo parte subito
  } else {
    Serial.println("Annullato");
    elapsed1 = millis();               // il secondo di rosso conta da qui
    digitalWrite(led1, HIGH);
    oneshot = true;                    // timer del LED rosso abilitato
    programma = NPROGRAMMI - 1;        // il prossimo clic sceglie il programma 1
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(led1, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(p1, INPUT);
  digitalWrite(led1, LOW);
  digitalWrite(led2, LOW);
}

void loop() {
  // --- compito 1: il pulsante
  if (digitalRead(p1) == HIGH) {
    if (!pressioneIniziata) {          // nuova pressione
      pressioneIniziata = true;
      doOnRise();
    }
    finePressione = millis();          // la pressione finisce, per ora, qui
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;         // 50 ms senza "premuto": fine confermata
    doOnFall();
  }

  // --- compito 2: lampeggio di conferma
  // nessun else: il LED verde resta com'è fra un cambio e l'altro,
  // e con un numero pari di cambi il lampeggio finisce sempre a LED spento
  if (count > 0 && millis() - elapsed > TBLINK) {
    elapsed = millis();
    digitalWrite(led2, !digitalRead(led2));
    count--;
  }

  // --- compito 3: spegnimento del LED rosso
  if (oneshot && millis() - elapsed1 > TROSSO) {
    oneshot = false;
    digitalWrite(led1, LOW);
  }

  delay(1);  // solo per il simulatore: si può togliere
}
```

**Risposte alle domande**

1. Ogni lampo è fatto di due cambi, acceso e poi spento, quindi per N lampi servono 2N cambi. Se il
   contatore parte da N si vede la metà dei lampi, e con N dispari il LED resta acceso alla fine,
   finché una nuova pressione non lo spegne.
2. La condizione `millis() - elapsed > TBLINK` è vera una sola volta ogni 500 ms e falsa in tutti gli
   altri giri del `loop()`. Un `else` su quella condizione spegnerebbe il LED al giro successivo a ogni
   accensione: il LED resterebbe acceso circa 1 ms e si vedrebbe appena, o per niente.
3. `doOnFall()` viene chiamata quando il rilascio è confermato, cioè più di 50 ms dopo il rilascio vero:
   `millis() - inizioPressione` sovrastimerebbe la durata di circa 50 ms (`TDEB`), e una pressione di
   2950 ms verrebbe presa per lunga. `finePressione` è l'ultima lettura "premuto", quindi
   `finePressione - inizioPressione` è la durata vera.
4. Alla pressione chi preme vede subito il LED spegnersi, e sa che il clic è stato preso. In
   `doOnFall()` il lampeggio continuerebbe per tutta la pressione, anche per i 3 s di una pressione
   lunga, mescolando la conferma vecchia con il gesto nuovo.
5. La versione 1 prende lo spike per una pressione e, 50 ms dopo, per un rilascio breve: è un clic, quindi
   il programma avanza di uno e il LED lampeggia senza che nessuno abbia toccato il pulsante. Lo
   eviterebbe la versione a livello stabile con `changed()`.

**Verifica in simulazione**

Quattro clic distanziati: `Programma 1`, `2`, `3`, `1` con 1, 2, 3 e 1 lampi, ogni lampo acceso
500 ms. Pressione di 3,5 s: `Annullato`, rosso acceso 1 s, poi il clic successivo dà `Programma 1`.
Pressione di 2,9 s: il programma avanza. Clic durante un lampeggio: il lampeggio si interrompe e
riparte quello nuovo, intero.

## Esercizio 4: serratura a combinazione con un solo pulsante

Una cassetta di sicurezza ha un solo pulsante. La combinazione è fatta di tre cifre e ogni cifra si inserisce con un numero di clic: per la combinazione 2-1-3 si fanno due clic, una pausa, un clic, una pausa, tre clic. Realizzate la serratura.

**Obiettivo**

Contare i clic di ogni cifra, capire dalla pausa quando una cifra è finita, raccogliere le cifre in un array e confrontarle con la combinazione solo alla fine. Il pulsante deve rispondere sempre, anche mentre i LED segnalano qualcosa.

**Circuito in Tinkercad** (Arduino Uno R3)

| Componente | Collegamento | A cosa serve |
| --- | --- | --- |
| Pulsante | tra il pin 2 e 5V | premuto porta il pin 2 a HIGH |
| Resistenza 10 kΩ | tra il pin 2 e GND | pull-down: a riposo il pin 2 legge LOW |
| LED giallo | pin 12, con resistenza da 220 Ω | cifra registrata |
| LED verde | pin 11, con resistenza da 220 Ω | serratura aperta |
| LED rosso | pin 10, con resistenza da 220 Ω | combinazione errata o annullata |

Nell'editor del codice scegliete la modalità Testo. Il Monitor seriale va aperto a 9600 baud.

**Requisiti**

1. La combinazione è fissa nel codice: `const byte COMBINAZIONE[3] = {2, 1, 3};`
2. I clic di una cifra si contano finché fra un rilascio e la pressione successiva passano meno di `TCLICK = 600` ms. Dopo 600 ms senza clic la cifra è finita: si stampa `Cifra: N` e il LED giallo fa un lampo di 150 ms.
3. Dopo la terza cifra si confronta la combinazione:
    - giusta: si stampa `Aperto` e il LED verde resta acceso 3 s;
    - sbagliata: si stampa `Errato` e il LED rosso resta acceso 2 s.

    In tutti e due i casi l'inserimento ricomincia dalla prima cifra.
4. Una pressione lunga (2 s o più, decisa al rilascio) annulla l'inserimento in corso: si stampa `Annullato`, il LED rosso resta acceso 500 ms e si riparte dalla prima cifra. La pressione lunga non conta come clic.
5. Se dopo una cifra passano 5 s senza clic, l'inserimento ricomincia: si stampa `Tempo scaduto`.
6. Ogni pressione conta una sola volta, anche se il contatto rimbalza.
7. Facoltativo: dopo 3 combinazioni errate di fila la serratura si blocca per 10 s; il LED rosso lampeggia (250 ms) e i clic vengono ignorati. Si stampa `Bloccato` e poi `Sbloccato`.

**Vincoli sul codice**

- Nessun `delay()`; tutte le differenze di tempo come `millis() - t > durata`, con variabili `unsigned long`.
- Il pulsante usa la versione 1 di [pulsanti-rilascio.md](pulsanti-rilascio.md): `pressioneIniziata` e `finePressione`.
- `doOnRise()` salva l'istante in `inizioPressione`. `doOnFall()` calcola la durata con `finePressione - inizioPressione`: se è lunga annulla, altrimenti aumenta clic e salva in `tRil` l'istante del rilascio.
- La fine di una cifra si controlla in un compito separato del `loop()`, con la condizione `clic > 0 && !pressioneIniziata && millis() - tRil > TCLICK`.
- Le cifre inserite vanno in un array `byte inserite[3]`, con un indice della cifra corrente.
- Ogni LED che resta acceso per un tempo ha la sua variabile con l'istante di accensione e un compito separato che lo spegne.
- Costanti: `TCLICK = 600`, `TLUNGA = 2000`, `TSCADENZA = 5000`.

**Come provarlo**

- [ ] 2 clic, pausa, 1 clic, pausa, 3 clic: tre lampi gialli, poi `Aperto` e verde acceso 3 s.
- [ ] 1 clic, pausa, 1 clic, pausa, 1 clic: `Errato` e rosso acceso 2 s.
- [ ] 2 clic, pausa, poi pressione di 3 s: `Annullato`; poi la combinazione giusta apre.
- [ ] 2 clic, pausa, poi attendete 6 s: `Tempo scaduto`; poi la combinazione giusta apre.
- [ ] Due clic con 700 ms di pausa fra l'uno e l'altro: vengono registrate due cifre "1".
- [ ] Mentre il verde o il rosso sono accesi, il pulsante risponde: si può iniziare una nuova combinazione.
- [ ] (Facoltativo) Tre combinazioni errate: `Bloccato`, rosso lampeggiante, clic ignorati per 10 s, poi `Sbloccato`.

**Cosa consegnare**

1. Il link al progetto Tinkercad, condiviso in sola lettura.
2. Il codice completo, con un commento su ogni riga che riguarda i tempi.
3. Il diagramma degli stati della serratura (in attesa, inserimento, aperta, errata, ed eventualmente bloccata) con gli eventi che fanno passare da uno all'altro.
4. Le risposte alle domande.

**Domande**

1. Perché qui `TCLICK` vale 600 ms e non 400 ms come nel selettore del programma? Che cosa peggiora allungandolo ancora?
2. Che cosa succede se fra il primo e il secondo clic di una cifra passano 650 ms? E se fra due cifre passano solo 300 ms?
3. A che cosa serve il tempo di scadenza di 5 s? Che cosa succederebbe senza, se qualcuno inserisse una sola cifra e se ne andasse?
4. Perché la combinazione si confronta solo dopo la terza cifra, e non cifra per cifra con un errore subito alla prima sbagliata?
5. Uno spike di 2 ms a pulsante rilasciato che effetto ha sull'inserimento? Per una serratura è un problema di sicurezza o solo di comodità? Quale tecnica di debounce lo eviterebbe?

### Soluzione dell'esercizio 4

```cpp
const byte P1         = 2;           // pulsante, pull-down: premuto = HIGH
const byte LED_GIALLO = 12;          // cifra registrata
const byte LED_VERDE  = 11;          // serratura aperta
const byte LED_ROSSO  = 10;          // errata, annullata, bloccata
const byte COMBINAZIONE[3] = {2, 1, 3};
const unsigned long TDEB      = 50;     // ms senza "premuto" per confermare il rilascio
const unsigned long TCLICK    = 600;    // pausa che chiude una cifra
const unsigned long TLUNGA    = 2000;   // da qui la pressione annulla
const unsigned long TSCADENZA = 5000;   // inserimento abbandonato
const unsigned long TGIALLO   = 150;    // lampo della cifra registrata
const unsigned long TVERDE    = 3000;   // serratura aperta
const unsigned long TERRATO   = 2000;   // rosso per combinazione errata
const unsigned long TANNULLA  = 500;    // rosso per annullamento
const unsigned long TBLOCCO   = 10000;  // durata del blocco
const unsigned long TLAMPO    = 250;    // mezzo periodo del rosso durante il blocco
const byte MAXERRORI = 3;

bool pressioneIniziata = false;      // pressione iniziata, fine non ancora confermata
unsigned long finePressione = 0;     // ultima lettura "premuto": la fine, per ora
unsigned long inizioPressione = 0;   // prima lettura "premuto" della pressione
byte clic = 0;                       // clic della cifra in corso
unsigned long tRil = 0;              // istante dell'ultimo rilascio
byte inserite[3];                    // cifre inserite
byte indice = 0;                     // cifra corrente (0..2)
unsigned long tCifra = 0;            // istante dell'ultima cifra registrata
byte errori = 0;                     // combinazioni errate di fila
bool bloccato = false;
unsigned long tBlocco = 0;           // inizio del blocco
unsigned long tLampo = 0;            // ultimo cambio del rosso durante il blocco
bool rossoAcceso = false;
bool giallo = false, verde = false, rosso = false;   // LED accesi a tempo
unsigned long tGiallo = 0, tVerde = 0, tRosso = 0;   // istanti di accensione
unsigned long durataRosso = 0;       // per quanto deve restare acceso il rosso

void accendiRosso(unsigned long durata) {
  rosso = true;
  tRosso = millis();
  durataRosso = durata;
  digitalWrite(LED_ROSSO, HIGH);
}

void confronta() {
  bool giusta = true;
  for (byte i = 0; i < 3; i++) {
    if (inserite[i] != COMBINAZIONE[i]) giusta = false;
  }
  if (giusta) {
    Serial.println("Aperto");
    verde = true;
    tVerde = millis();
    digitalWrite(LED_VERDE, HIGH);
    errori = 0;
  } else {
    Serial.println("Errato");
    errori++;
    if (errori >= MAXERRORI) {        // facoltativo: blocco
      Serial.println("Bloccato");
      bloccato = true;
      tBlocco = millis();
      tLampo = millis();
      errori = 0;
      rosso = false;                  // il rosso ora lo comanda il blocco
      rossoAcceso = true;
      digitalWrite(LED_ROSSO, HIGH);
    } else {
      accendiRosso(TERRATO);
    }
  }
  indice = 0;                         // si riparte dalla prima cifra
}

void registra(byte n) {
  Serial.print("Cifra: ");
  Serial.println(n);
  inserite[indice] = n;
  indice++;
  tCifra = millis();                  // la scadenza conta da qui
  giallo = true;
  tGiallo = millis();
  digitalWrite(LED_GIALLO, HIGH);
  if (indice == 3) confronta();
}

void doOnRise() {
  // PRESSIONE: si ricorda quando è cominciata
  inizioPressione = millis();
}

void doOnFall() {
  // RILASCIO: lunga = annulla, breve = un clic in più
  if (bloccato) return;               // durante il blocco i clic sono ignorati
  unsigned long durata = finePressione - inizioPressione;
  if (durata >= TLUNGA) {
    Serial.println("Annullato");
    clic = 0;
    indice = 0;
    accendiRosso(TANNULLA);
  } else {
    clic++;
    tRil = millis();                  // la pausa riparte da adesso
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(P1, INPUT);                 // pull-down esterno da 10 kOhm
  pinMode(LED_GIALLO, OUTPUT);
  pinMode(LED_VERDE, OUTPUT);
  pinMode(LED_ROSSO, OUTPUT);
}

void loop() {
  // --- compito 1: il pulsante (versione 1)
  if (digitalRead(P1) == HIGH) {
    if (!pressioneIniziata) {
      pressioneIniziata = true;
      doOnRise();
    }
    finePressione = millis();
  } else if (pressioneIniziata && millis() - finePressione > TDEB) {
    pressioneIniziata = false;
    doOnFall();
  }

  // --- compito 2: fine di una cifra
  if (clic > 0 && !pressioneIniziata && millis() - tRil > TCLICK) {
    registra(clic);                   // 600 ms senza clic: cifra finita
    clic = 0;
  }

  // --- compito 3: scadenza dell'inserimento
  if (indice > 0 && clic == 0 && !pressioneIniziata && millis() - tCifra > TSCADENZA) {
    Serial.println("Tempo scaduto");
    indice = 0;
  }

  // --- compito 4: LED a tempo
  if (giallo && millis() - tGiallo > TGIALLO) {
    giallo = false;
    digitalWrite(LED_GIALLO, LOW);
  }
  if (verde && millis() - tVerde > TVERDE) {
    verde = false;
    digitalWrite(LED_VERDE, LOW);
  }
  if (rosso && millis() - tRosso > durataRosso) {
    rosso = false;
    digitalWrite(LED_ROSSO, LOW);
  }

  // --- compito 5 (facoltativo): blocco
  if (bloccato) {
    if (millis() - tLampo > TLAMPO) {
      tLampo = millis();
      rossoAcceso = !rossoAcceso;
      digitalWrite(LED_ROSSO, rossoAcceso);
    }
    if (millis() - tBlocco > TBLOCCO) {
      bloccato = false;
      rossoAcceso = false;
      digitalWrite(LED_ROSSO, LOW);
      Serial.println("Sbloccato");
    }
  }
}
```

**Risposte alle domande**

1. Ogni cifra è fatta di più clic di fila, e mentre li conta chi preme rallenta: con 400 ms una pausa
   un po' più lunga fra due clic della stessa cifra la spezzerebbe in due. Allungando ancora,
   l'inserimento diventa lento (ogni cifra viene registrata `TCLICK` dopo l'ultimo clic) e le pause
   fra una cifra e l'altra devono essere sempre più lunghe.
2. Con 650 ms fra due clic della stessa cifra la cifra si chiude dopo il primo clic e il secondo inizia la
   cifra successiva: per esempio 2-1-3 diventa 1-1-1 più un clic avanzato, e la combinazione è
   rifiutata (in simulazione due clic a 700 ms di distanza danno due cifre "1"). Con solo 300 ms fra due
   cifre le due cifre si fondono in una: 2 e 1 diventano 3.
3. Senza scadenza una cifra lasciata a metà resterebbe in memoria. Il prossimo utente inserirebbe tre
   cifre, ma la prima registrata sarebbe quella vecchia: la sua combinazione giusta verrebbe rifiutata e
   l'inserimento resterebbe sfasato finché qualcuno non sbaglia o annulla.
4. Segnalare l'errore alla prima cifra sbagliata dice a chi prova a indovinare quali cifre sono giuste.
   Se ogni cifra va da 1 a 5, così basterebbero al massimo 5 + 5 + 5 = 15 tentativi, invece dei
   5 × 5 × 5 = 125 che servono quando si scopre solo alla fine se la combinazione è giusta.
5. Lo spike è preso per un clic: aggiunge un clic alla cifra in corso o ne crea una in più, e la
   combinazione viene rifiutata. Non può aprire la serratura da solo, quindi non è un pericolo diretto,
   ma conta come un errore: tre errori di fila bloccano la serratura per 10 s, e un disturbo ripetuto
   impedirebbe di aprirla. Lo eviterebbe la versione a livello stabile con `changed()`, che conferma
   anche la pressione.

**Verifica in simulazione**

2-1-3: tre cifre, `Aperto`, verde acceso 3 s. 1-1-1: `Errato`. Due clic e poi una pressione di
3 s: `Annullato`, e la combinazione giusta apre. Due clic e poi 6 s di attesa: `Tempo scaduto`, e la
combinazione giusta apre. Due clic a 700 ms di distanza: due cifre "1". Tre combinazioni errate di
fila: `Bloccato`, rosso lampeggiante, clic ignorati per 10 s, poi `Sbloccato`, e la combinazione
giusta apre.
