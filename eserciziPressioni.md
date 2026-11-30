>[Torna all'indice](indexpulsanti.md)

# Esercizi su pressioni brevi, pressioni lunghe e conteggio dei clic: consegne e soluzioni

Due esercizi da realizzare in Tinkercad con Arduino Uno R3. Gli argomenti sono quelli di
[pressioni-lunghe-conteggio.md](pressioni-lunghe-conteggio.md): la durata di una pressione, la
pressione lunga riconosciuta mentre il pulsante è premuto e il conteggio temporizzato dei clic.
In tutti e due il pulsante si gestisce con la versione 1 di [pulsanti-rilascio.md](pulsanti-rilascio.md)
(variabili `pressioneIniziata` e `finePressione`).

| Esercizio | Argomento | Soluzione |
| --- | --- | --- |
| [1. Interruttore della luce e della ventola del bagno](#esercizio-1-interruttore-della-luce-e-della-ventola-del-bagno) | pressione breve al rilascio, pressione lunga mentre il pulsante è premuto | [soluzione](#soluzione-dellesercizio-1) |
| [2. Selettore del programma a clic](#esercizio-2-selettore-del-programma-a-clic) | conteggio temporizzato dei clic, annullamento con pressione lunga | [soluzione](#soluzione-dellesercizio-2) |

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

