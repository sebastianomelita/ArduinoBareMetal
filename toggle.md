
>[Torna all'indice generale](index.md) >[versione in Python](togglepy.md)

## **PULSANTI ATTIVI SU UN FRONTE**

###  **PULSANTE TOGGLE**

Si vuole realizzare un pulsante con una memoria dello stato che possa essere modificata ad ogni pressione. Pressioni successive in sequenza accendono e spengono un led. Quindi, a seconda da quando si comincia, pressioni in numero pari accendono mentre quelle in numero dispari spengono, oppure al contrario, pressioni in numero pari spengono mentre quelle in numero dispari accendono.

Inizialmente si potrebbe essere tentati di provare seguente soluzione, adattando la strategia del pulsante precedente introducendo una variabile che conservi lo stato del pulsante che chiameremo **closed**.

```C++
byte in;
byte led = 13;
byte pulsante =2;
boolean closed=false; // stato pulsante
void setup()
{
	pinMode(led, OUTPUT);
	pinMode(pulsante, INPUT);
}

void loop()
{
	in = digitalRead(pulsante);
	if(in==HIGH){ // selezione del livello alto (logica di comando)
		closed = !closed;
		digitalWrite(led,closed);  //scrittura uscita
	}
}
```
Purtroppo questa soluzione ha un paio di **problemi** che ne pregiudicano il **funzionamento corretto**.

**Il primo** è relativo alla **selezione del tipo di evento in ingresso**. In questa soluzione viene rilevata la pressione del pulsante **sul livello** dell’ingresso. Il problema è che il livello viene rilevato per tutto il tempo che il tasto è premuto mediante una lettura per ogni loop(). Il numero di queste letture è imprevedibile sia perché sono moltissime al secondo e sia perché la durata della pressione dipende dall’utente. In più, ad ogni lettura viene modificato lo stato del pulsante con l’istruzione closed=!closed, ne consegue che lo stato finale del pulsante è il risultato di una catena di commutazioni che termina dopo un tempo casuale: abbiamo realizzato una slot machine!.

###  **RILEVATORE DI TRANSITO**

Si vuole realizzare un rilevatore del transito di un oggetto su una fotocellula. Poichè la fotocellula legge l'assenza del fascio luminoso di ritorno, la sua uscita è ripetutamente vera fino a che l'oggetto non ha completato il suo passaggio. Un passaggio temporalmente lungo genera letture ripetute del transito segnalando più oggetti in corrispondenza di uno solo.

## **SOLUZIONE**

La **soluzione** è **modificare il tipo di selezione** **dell’evento** in ingresso, che deve stavolta avvenire sui **fronti** piuttosto che sui livelli. I fronti sono due, **salita** o **discesa**. Se si rileva il fronte di **salita** si cattura l’evento di **pressione** del pulsante, se si rileva il fronte di **discesa** si cattura l’evento di **rilascio** del pulsante. Ma come facciamo a capire quando siamo in presenza di un **evento di fronte**? Di salita o di discesa?

![fronti](fronti.gif)

Un **evento di fronte** si può rilevare in due modi:

- **Polling degli ingressi.** Lo scopo è rilevare una **transizione di livello**. Si tratta di campionare periodicamente il livello di un ingresso con l’obiettivo di rilevare un fronte. Un fronte può essere **rilevato** sostanzialmente in **due maniere**:

     - analisi su **due loop consecutivi**, memorizzando sempre l’ultimo campione misurato (il **valore corrente**) su una **variabile globale**. Al **loop successivo** questo valore sarà diventato il **valore precedente** da **confrontare** col nuovo valore corrente, alla ricerca di eventuali variazioni (**fronti**). Il polling, cioè il campionamento, può essere effettuato ad ogni loop, o può essere **decimato**, cioè eseguito periodicamente **ogni tot loop scartati** (decimati). La **misura** in questo metodo **non è mai bloccante,** non essendo necessarie attese per rilevare un fronte.

     - analisi su un **unico loop**, sfruttando le **attese bloccanti** di un **thread** fino al valore **opposto** a quello che ha attivato la misura, ciò garantisce che la prima lettura di un ingresso è sempre il **primo fronte** (ad es., di salita al valore HIGH). Appena l’attesa sul valore opposto (WaitUntil LOW) termina, allora accade la **rilevazione** certa del secondo **fronte** (discesa). La **misura** in questo metodo **è sempre bloccante,** essendo necessaria almeno una attesa per rilevare un fronte.

- **Interrupt o eventi.** Su alcune porte di un microcontrollore può essere abilitato il riconoscimento di un evento di interrupt, segnalabile, a scelta, su fronte di salita, fronte di discesa, entrambi i fronti. L’interrupt determina la **chiamata asincrona** di una funzione di servizio che esegue il codice con la logica di comando in risposta all’evento. La funzione è definita esternamente al loop() principale e la sua esecuzione è del tutto indipendente da questo. 

In figura sono evidenziati i **campionamenti** eseguibili, ad esempio, ad ogni loop(), oppure ad intervalli di tempo preordinati stabiliti da uno schedulatore.

![transizioni](transizioni.png)

Si nota chiaramente che in corrispondenza di ogni fronte, prima e dopo, si misurano differenze di livello. In particolare si può avere:

- Un **fronte di salita** se la **transizione** avviene dal livello basso a quello alto

- Un **fronte di discesa** se la **transizione** avviene dal livello alto a quello basso

Se un rilevatore si limita a segnalare un **generico fronte**, allora per stabilire in quale ci troviamo, basta determinare, al momento della segnalazione, in **quale livello** si trova **l’ingresso**: se è al livello alto è un fronte di salita, se è a quello basso è un fronte di discesa.

Il **secondo problema** è costituito dal fenomeno dei **rimbalzi**. Si palesano come una sequenza di rapide oscillazioni che hanno sia fronti di salita che di discesa. Se l’accensione di un led è associata ad un fronte e il suo spegnimento a quello successivo, allora la pressione di un pulsante realizza, di fatto, la solita slot machine…è necessario un algoritmo di debouncing.

Gli esempi successivi sono stati esposti relativamente al problema del **pulsante toggle** premendo il quale, ad ogni lettura di un fronte, si genera la modifica di una opportuna **variabile di stato** (```stato``` negli esempi).

A ben vedere, le soluzioni proposte di seguito possono essere tutte facilmente adattate alla realizzazione di un **sensore di transito** sostituendo la pressione del pulsante con la lettura del sensore e interpretando la variabile ```stato``` con la **variabile di stato** che deve tenere traccia del passaggio rilevato.

Pulsante toggle con rilevazione del fronte di salita (pressione) e con antirimbalzo realizzato con una **schedulazione ad eventi (time tick)**  (per una spiegazione dettagliata dei time tick si rimanda a [schedulatore di compiti basato sui time tick](tasksched.md)):

```C++
#define tbase  100  // periodo base in milliseconds
unsigned long precm;
//unsigned long step;
byte pari, in;
byte precval, val;
byte led = 13;
byte pulsante =2;
byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
// utilizzare variabili globali è una maniera per ottenere
// che il valore di una variabile persista tra chiamate di funzione successive
// situazione che si verifica se la funzione è richiamata dentro il loop()

void setup()
{
	precm=0;
	pinMode(led, OUTPUT);
	pinMode(pulsante, INPUT);
	precval=LOW;
}

void loop()
{
	//schedulatore ad eventi con funzione di antirimbalzo
	if((millis()-precm) >= tbase){  	//se è passato un periodo tbase dal precedente periodo	
		precm = millis();             	//preparo il tic successivo azzerando il conteggio del tempo ad adesso

		//codice eseguito al tempo stabilito
		val = digitalRead(pulsante);  // lettura ingressi
		if(precval==LOW && val==HIGH){ // rivelatore di fronte di salita
			stato = !(stato); // impostazione dello stato del toggle
		}
		precval=val;  //memorizzazione livello loop precedente
		digitalWrite(led,stato); // scrittura uscite
	}
}
```

## **Attivazione di una logica qualsiasi sul fronte di salita**

```C++
// APPROCCIO CON MILLIS() (NON BLOCCANTE)                  | // APPROCCIO CON DELAY() (BLOCCANTE)
                                                           |
unsigned long precm = 0;                                   | unsigned long precm = 0;
const unsigned long tbase = 50; // millisecondi            | const unsigned long tbase = 50; // millisecondi 
int val, precval = LOW;                                    | int val, precval = LOW;  
int stato, nuovoStato;                                     | int stato, nuovoStato;  
int P1 = 2; 			                           | int P1 = 2;   
                                                           |    
							   |	 
void loop() {                                              |   
  if((millis()-precm) >= tbase) {    			   |   
    precm = millis();  					   | void loop() {
                                                           |    // Lettura diretta del pulsante senza schedulazione
    val = digitalRead(P1);  			           |    val = digitalRead(P1);  
                                                           | 
    if(precval==LOW && val==HIGH) { /* fronte di salita*/  |    if(precval==LOW && val==HIGH) { 
      stato = nuovoStato;/*impostazione del nuovo stato*/  |       stato = nuovoStato; // impostazione del nuovo stato
      updateOutputsInP1(stato); /*scrittura uscite*/       |       updateOutputsInP1(stato); 
    }                                                      |    }
    precval=val; /*memorizza livello loop precedente*/     |    precval=val;  
  }                                                        |    
                                                           |    delay(50);  // debouncer
  // Qui il programma può eseguire altre operazioni        | }
  // mentre attende che passi il tempo tbase               | 
}                                                          |
```

- **```precval```**: rappresenta il valore dell'**ingresso** campionato al **timeout precedente**
- **```val```**: rappresenta il valore dell'**ingresso** campionato al **timeout corrente**. Se val è **diverso** da precval allora ho rilevato un **fronte** tra il valore attuale e il valore al tempo di riferimento (timeout precedente).
- **```precm```**: rappresenta il valore del **tempo** al **timeout**. E' **misurato** con ```millis()``` ed è il tempo di **riferimento** della condizione per determinare il **successivo timeout**.
- **```(millis()-precm)```**: rappresenta il tempo trascorso dall'ultimo timeout, cioè dall'ultimo riferimento temporale noto.
- **```(millis()-precm) >= tbase```**: è la condizione di rilevazione del **nuovo timeout**
- **```tbase```**: è il tempo tra un timeout e l'altro
- il **corpo dell'if**, le istruzioni contenute nel blocco then dell'if, viene esegito **periodicamente** ad ogni timeout. Gli eventi che si estinguono tra un timeout e l'altro non possono essere rilevati (rimbalzi).

## **Attivazione di una logica qualsiasi su un fronte con timer SW**

```C++
// APPROCCIO CON MILLIS() - FRONTE SALITA                  | // APPROCCIO CON MILLIS() - FRONTE DISCESA
                                                           |
                                                           | 
const unsigned long tbase = 50; // millisecondi            | const unsigned long tbase = 50; // millisecondi
int val, precval = LOW;                                    | int val, precval = HIGH;  
int stato, nuovoStato;                                     | int stato, nuovoStato;
int P1 = 2;                                         	   | int P1 = 2;
DiffTimer deb;                                             | DiffTimer deb;
                                                           |
void setup() {                                             | void setup() {
  deb.start(); // il timer va avviato                      |   deb.start(); // il timer va avviato
}                                                          | }
                                                           | 
void loop() {                                              | void loop() {
  if(deb.get() >= tbase) {                                 |   if(deb.get() >= tbase) {
    deb.reset();                                           |     deb.reset();
                                                           |     
    val = digitalRead(P1);                          	   |     val = digitalRead(P1);
                                                           | 
    if(precval==LOW && val==HIGH) {                        |     if(precval==HIGH && val==LOW) { 
      stato = nuovoStato;                                  |       stato = nuovoStato; 
      updateOutputsInP1(stato);                            |       updateOutputsInP1(stato); 
    }                                                      |     }
    precval=val;                                           |     precval=val;  
  }                                                        |   }
                                                           | 
  // Altre operazioni possibili                            |   // Altre operazioni possibili
}                                                          | }
```

- **```precval```**: rappresenta il valore dell'**ingresso** campionato al **timeout precedente**
- **```val```**: rappresenta il valore dell'**ingresso** campionato al **timeout corrente**. Se val è **diverso** da precval allora ho rilevato un **fronte** tra il valore attuale e il valore al tempo di riferimento (timeout precedente).
- Il valore del **tempo** al **timeout** è **campionato** (internamente al timer) al momento della chiamta a ```deb.reset()``` ed è il tempo di **riferimento** della condizione per determinare il **successivo timeout**.
- **```deb.get()```**: rappresenta il tempo trascorso dall'ultimo timeout, cioè dall'ultimo riferimento temporale noto.
- **```deb.get() >= tbase```**: è la condizione di rilevazione del **nuovo timeout**
- **```tbase```**: è il tempo tra un timeout e l'altro
- il **corpo dell'if**, le istruzioni contenute nel blocco then dell'if, viene esegito **periodicamente** ad ogni timeout. Gli eventi che si estinguono tra un timeout e l'altro non possono essere rilevati (rimbalzi).
- **```deb.start()```** nel ```setup()``` è necessario: un ```DiffTimer``` non avviato restituisce sempre 0 e il campionamento non partirebbe mai.

## **Attivazione immediata di una logica qualsiasi su un fronte**

```C++
// APPROCCIO CON TIMER - FRONTE SALITA                     | // APPROCCIO CON TIMER - FRONTE DISCESA
                                                           |
                                                           |
int stato, nuovoStato;                                     | int stato, nuovoStato;
int P1 = 2;                                                | int P1 = 2;
DiffTimer debt;                                            | DiffTimer debt;
                                                           |
void loop() {                                              | void loop() {
  if (digitalRead(P1)) {                                   |   if (!digitalRead(P1)) {
    if(!debt.timerState){                                  |     if(!debt.timerState){
      debt.start();                                        |       debt.start();
      doOnRise();                                          |       doOnFall();
    }                                                      |     }
    debt.reset(); // ancora premuto: riparte               |     debt.reset(); // ancora premuto: riparte
  } else if(debt.get() > 50) {                             |   } else if(debt.get() > 50) { // disarmo del timer al timeout
    debt.stop(); // disarmo del timer                      |     debt.stop(); // disarmo del timer
    debt.reset();                                          |     debt.reset();
    doOnFall();                                            |     doOnRise();
    // Altre operazioni possibili                          |     // Altre operazioni possibili
  }                                                        |   }
}                                                          | }
```
- la rilevazione del **primo fronte** è immediata, dato che non deve attendere mai il periodo stabilito da un timer.
- la rilevazione del **secondo fronte** (opposto al precedente) avviene dopo **50 msec di livello stabile**: il timer riparte a ogni lettura del primo livello, quindi anche a ogni rimbalzo, e scade solo quando i rimbalzi del rilascio sono finiti.
- **```debt.reset()```** nel primo ramo fa ripartire il conteggio a ogni lettura del primo livello. Senza, il timer misurerebbe il tempo dalla pressione e al rilascio sarebbe già scaduto: la prima lettura in mezzo ai rimbalzi farebbe scattare il secondo fronte, e il rimbalzo successivo verrebbe preso per un nuovo primo fronte.
- **```debt.get()```**: rappresenta il tempo trascorso dall'ultima lettura del primo livello.

## Debounce con millis()

| Fronte di SALITA | Fronte di DISCESA |
|---|---|
| Esegue `doOnRise()` subito sul fronte, `doOnFall()` dopo 50 ms di stato basso stabile | Esegue `doOnFall()` subito sul fronte, `doOnRise()` dopo 50 ms di stato alto stabile |

### Approccio con millis() – fronte di salita

```cpp
int P1 = 2;
unsigned long finePressione = 0;   // ultima lettura "premuto"
bool pressioneIniziata = false;    // equivalente di deb.timerState

void loop() {
  if (digitalRead(P1)) {
    if (!pressioneIniziata) {             // timer non attivo
      pressioneIniziata = true;           // deb.start()
      doOnRise();
    }
    finePressione = millis();             // ancora premuto: il conteggio riparte
  } else if (pressioneIniziata && millis() - finePressione > 50) { // deb.get() > 50
    pressioneIniziata = false;            // deb.stop() + deb.reset()
    doOnFall();
    // Altre operazioni possibili
  }
}
```

### Approccio con millis() – fronte di discesa

```cpp
int P1 = 2;
unsigned long finePressione = 0;   // ultima lettura "premuto"
bool pressioneIniziata = false;    // equivalente di deb.timerState

void loop() {
  if (!digitalRead(P1)) {
    if (!pressioneIniziata) {             // timer non attivo
      pressioneIniziata = true;           // deb.start()
      doOnFall();
    }
    finePressione = millis();             // ancora premuto: il conteggio riparte
  } else if (pressioneIniziata && millis() - finePressione > 50) { // deb.get() > 50
    pressioneIniziata = false;            // deb.stop() + deb.reset()
    doOnRise();
    // Altre operazioni possibili
  }
}
```

### Corrispondenze DiffTimer → millis()

| DiffTimer | millis() |
|---|---|
| `deb.start()` | `pressioneIniziata = true;` |
| `deb.reset()` a ogni lettura "premuto" | `finePressione = millis();` a ogni lettura "premuto" |
| `deb.timerState` | `pressioneIniziata` |
| `deb.get()` | `millis() - finePressione` |
| `deb.stop(); deb.reset();` | `pressioneIniziata = false;` |

> **Nota:** `millis() - finePressione` va sempre scritto come sottrazione tra `unsigned long`.
> Così il conteggio resta corretto anche quando `millis()` riparte da zero, dopo circa 49 giorni.

## **Attivazione immediata di una logica qualsiasi su un fronte senza debouncer**

```C++
// APPROCCIO CON TIMER    - FRONTE SALITA                  | // APPROCCIO CON TIMER - FRONTE DISCESA
                                                           |
bool high = false;                                         | bool low = false;
int stato, nuovoStato;                                     | int stato, nuovoStato;
int P1 = 2;                                         	   | int P1 = 2;
                                                           | 
void loop() {                                              | void loop() {
  if (digitalRead(P1)) {                                   |   if (!digitalRead(P1)) {
    if(!high){                                             |     if(!low){
      high = true;                                         |        low = true;
      doOnRise();                                          |        doOnFall();
    }                                                      |     }
  } else if (high){                                        |   } else if (low){
    high = false;                                          | 	 low = false;
    doOnFall();                                            |     doOnRise();                                
    // Altre operazioni possibili                          |     // Altre operazioni possibili
  }                                                        |   }    
}                                                          | }    
```
- sia la rilevazione del **primo fronte** che quella del **secondo fronte** sono immediate, dato che non si deve attendere mai il periodo stabilito da un timer.
- **non c'è antirimbalzo**: va usato solo con segnali puliti (uscite logiche, sensori elettronici) oppure leggendo l'ingresso con un periodo maggiore della durata dei rimbalzi, come negli esempi schedulati.
  
## **Attivazione di una logica qualsiasi su un fronte con waitUntil()**

E' un approccio bloccante che però è molto pratico per la realizzazione di pulsanti con memoria. E' opportuno adoperare questo pattern insieme ad altri task solo se questi sono ad esso sequenziali. Se devono essere eseguiti, in parallelo alla gestione del pulsante, altri task allora è opportuno utilizzare una soluzione non bloccante, oppure isolare i task che devono procedere in parallelo su ```loop()``` **a parte**, realizzati, ad esempio, mediante **timer HW** o **threads**.

```C++
// ATTIVAZIONE SUL FRONTE DI DISCESA  (PULL DOWN)      | // ATTIVAZIONE SUL FRONTE DI SALITA (PULL UP)
-------------------------------------------------------|------------------------------------------------------
int stato, nuovoStato;                                 | int stato, nuovoStato;
int P1 = 2;                                            | int P1 = 2;
void doOnFall(){                                       | void doOnRise(){
   stato = nuovoStato;                                 |     stato = nuovoStato;
   updateOutputsInP1(stato);                           |     updateOutputsInP1(stato);
}                                                      | }
// loop principale                                     | // loop principale
void loop() {                                          | void loop() {
  if(digitalRead(P1) == HIGH){                         |   if(digitalRead(P1) == LOW){
    doOnRise();                                        |     doOnFall();
    waitUntilInputLow(P1, 50);                         |     waitUntilInputHigh(P1, 50);
    doOnFall();                                        |     doOnRise();
  }                                                    |   }
}                                                      | }
                                                       |
// Attivazione quando il pulsante                      | // Attivazione quando il pulsante
// viene RILASCIATO (fronte di discesa)                | // viene RILASCIATO (fronte di salita)
```

> ```waitUntilInputLow()``` e ```waitUntilInputHigh()``` vanno definite nello sketch, come nella versione 5 di [pulsanti-bloccanti.md](pulsanti-bloccanti.md) (letture continue con ```millis()```): escono solo dopo ```t``` msec di livello di riposo **continuo**, perché ogni lettura del livello di pressione fa ripartire il conteggio. Così né un rimbalzo del rilascio né un'interruzione breve del contatto a pulsante premuto vengono presi per un rilascio. Le stesse funzioni sono anche nella libreria ```urutils.h```: se la includete, togliete le definizioni dallo sketch.

Ecco una scheda di **confronto** tra i due **approcci** per attivare una **logica** su **fronti diversi**:

Nella **colonna sinistra**:

- Codice che attiva la **logica** sul fronte di **DISCESA**
- Rileva prima quando il pulsante è premuto (HIGH)
- Esegue ```doOnRise()``` quando il pulsante viene premuto. E' **opzionale** e rappresenta quelle operazioni da fare **una sola volta** sul fronte di **salita** (pressione del pulsante), ad esempio, attivazione o reset di un timer.
- Attende con anti-rimbalzo che il pulsante venga **rilasciato** (LOW)
- **Cambia lo stato** quando il pulsante viene RILASCIATO
- ```updateOutputsInP1(stato)```, è eseguito una **sola volta**, quando il pulsante viene rilasciato. Serve a calcolare il **valore delle uscite** in funzione del valore della coppia (**ingresso, stato**).

Nella **colonna destra**:

- Codice per un pulsante in **PULL UP**, che attiva la **logica** sul fronte di **SALITA**
- Rileva prima quando il pulsante è premuto (LOW)
- Esegue ```doOnFall()``` quando il pulsante viene premuto. E' **opzionale** e rappresenta quelle operazioni da fare **una sola volta** sul fronte di **discesa** (pressione del pulsante), ad esempio, attivazione o reset di un timer.
- Attende con anti-rimbalzo che il pulsante venga **rilasciato** (HIGH)
- **Cambia lo stato** quando il pulsante viene RILASCIATO
- ```updateOutputsInP1(stato)```, è eseguito una **sola volta**, quando il pulsante viene rilasciato. Serve a calcolare il **valore delle uscite** in funzione del valore della coppia (**ingresso, stato**).

In entrambe le colonne lo stato cambia quando il pulsante viene **rilasciato**: la differenza è solo nel collegamento del pulsante. Nel pull-down il rilascio è il fronte di discesa, nel pull-up è il fronte di salita.

### **Toggle con antirimbalzo esterno con get()**

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include "urutils.h"
int led = 13;
byte pulsante = 12;
byte stato = LOW; // variabile globale che memorizza lo stato del pulsante
DiffTimer t1;
DiffTimer debt;

// oggetto pulsante senza debouncing
typedef struct
{
  byte state = LOW;
  byte val0 = LOW;

  bool toggle(byte val) {// toggle con debouncing
	if ((val == HIGH) && (val0 == LOW)){// rilevazione fronte di salita
		state = !state; // logica toggle
	}	
	val0 = val;	// aggiornamento livello precedente al livello attuale
	return val;     // ritorna il valore attuale del pulsante
  }
} ToggleBtn;

ToggleBtn bt1;// pulsante senza antirimbalzo incorporato

void blink(byte led){
	digitalWrite(led, !digitalRead(led)); 
}

void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  t1.start();// attivazione blink
  debt.start();// attivazione debouncer
}

// loop principale
void loop() {
  if(debt.get() > 50){// polling timer debouncer
        debt.reset();
        bt1.toggle(digitalRead(pulsante));// polling pulsante
  }
  if(t1.get() > 500){// polling timer blink
	t1.reset(); // riarmo timer blink
	if(bt1.state){// polling stato del toggle
		blink(led);
	}else{
		digitalWrite(led, LOW);
	}    
  }
  delay(10);
}
```

Simulazione online su Esp32 con Wowki del codice precedente: https://wokwi.com/projects/390695281576032257

### **Toggle con polling del rilascio temporizzato con get()**

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include "urutils.h"
int led = 13;
int led2 = 27;
byte pulsante = 12;
bool stato = LOW;
DiffTimer t1;
DiffTimer debt;

void blink(byte led) {
  digitalWrite(led, !digitalRead(led));
}

void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(led2, OUTPUT);
  pinMode(pulsante, INPUT);
  t1.start();// attivazione blink
}

// loop principale
void loop() {
  if (digitalRead(pulsante)) {// polling pulsante premuto
    debt.start();
    debt.reset();// ancora premuto: il conteggio riparte
  }else if (debt.get() > 50) { // disarmo del timer al timeout
    debt.stop(); // disarmo del timer
    debt.reset();
    stato = !stato;
    digitalWrite(led2, stato);
  }
  if (t1.get() > 1000) { // polling timer blink
    t1.reset(); // riarmo timer blink
    blink(led);
  }
  delay(10);
}
```

- Simulazione con esp32 su Wokwi: https://wokwi.com/projects/391110569888045057
- Simulazione con Arduino su Tinkercad: https://www.tinkercad.com/things/dRnl4iE20U1-toggle-timer-sw-su-fronte-di-discesa

### **Toggle con antirimbalzo incorporato**

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include "urutils.h"
int led = 13;
byte pulsante = 12;
byte stato = LOW; // variabile globale che memorizza lo stato del pulsante
DiffTimer t1;

// oggetto pulsante con debouncing
typedef struct
{
  unsigned long debtime = 50;
  byte state = LOW;
  byte val0 = LOW;
  DiffTimer _t1;// timer pulsante

  bool debtoggle(byte val) {// toggle con debouncing
	_t1.start(); // attiva il timer del pulsante (lo fa internamente una sola volta)
	if(_t1.get() > debtime){ // polling timer pulsante
    	_t1.reset();// riarmo timer pulsante
		if ((val == HIGH) && (val0 == LOW)){// rilevazione fronte di salita
			state = !state; // logica toggle
		}	
		val0 = val;	// aggiornamento livello precedente al livello attuale
	}
	return val;// ritorna il valore attuale del pulsante
  }
} ToggleBtn;

ToggleBtn bt1;// pulsante con antirimbalzo incorporato

void blink(byte led){
	digitalWrite(led, !digitalRead(led)); 
}

void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  t1.start();// attivazione blink
}

// loop principale
void loop() {
  bt1.debtoggle(digitalRead(pulsante));// polling pulsante
  if(t1.get() > 500){// polling timer blink
	t1.reset(); // riarmo timer blink
	if(bt1.state){// polling stato del toggle
		blink(led);
	}else{
		digitalWrite(led, LOW);
	}    
  }
  delay(10);
}
```

Simulazione online su Esp32 con Wowki del codice precedente: https://wokwi.com/projects/390633555619516417


### **Conta numeri sequenziale**

```C++
/*Realizzare un programma Arduino che dati due led, led1 e led2 ed un tasto, conta il numero di volte che 
si preme il tasto e si accende il led1 quando si raggiungono 10 pressioni e quando si raggiungono le 20 
si accende il led2, mentre quando si raggiungono le 30 si spegne tutto e si ricomincia da 0. Se è possibile, 
rendere, in qualche modo, le pressioni insensibili ai rimbalzi del tasto.
*/
int led1=13; // led associato alle porte
int led2=12;
int tasto=2;
int count; // indica quale led si spegne e poi il successivo che si accende quando lo incrementiamo

// attesa evento con tempo minimo di attesa
void waitUntilInputLow(int btn, unsigned t)
{
    do{
        while(digitalRead(btn) == HIGH){
            delay(t);
        }
        delay(t); // attesa fine rimbalzi del rilascio
    }while(digitalRead(btn) == HIGH); // rilascio confermato
}

void setup() 
{ 
  pinMode(led1,OUTPUT);
  pinMode(led2,OUTPUT);
  pinMode(tasto,INPUT);
  digitalWrite(led1,LOW); // nel pulldown è LOW
  digitalWrite(led2,LOW);
  count=0;
}

void loop() 
{
	//legge valore attuale dell'ingresso
	if(digitalRead(tasto)==HIGH){
		//fronte di salita
	        waitUntilInputLow(tasto,50);			// attendi finchè non c'è fronte di discesa
		//fronte di discesa
		count++;
		if(count==10)
		{
			digitalWrite(led1,HIGH);
		}
		else if(count==20)
		{
			digitalWrite(led1,LOW);
			digitalWrite(led2,HIGH);
		}
		else if(count==30)
		{
			digitalWrite(led1,LOW);
			digitalWrite(led2,LOW);
			count=0;
		}
      }
      delay(10);
}
```
Di seguito il link della simulazione online con Tinkercad su Arduino: https://www.tinkercad.com/things/6toP0Dc3v0x-copy-of-conta-numeri-schedulato/editel?tenant=circuits

### **Conta numeri ad eventi**

```C++
/*Realizzare un programma Arduino che dati due led, led1 e led2 ed un tasto, conta il numero di volte che 
si preme il tasto e si accende il led1 quando si raggiungono 10 pressioni e quando si raggiungono le 20 
si accende il led2, mentre quando si raggiungono le 30 si spegne tutto e si ricomincia da 0. Se è possibile, 
rendere, in qualche modo, le pressioni insensibili ai rimbalzi del tasto.
*/

//inizio variabili e costanti dello schedulatore (antirimbalzo)
#define tbase    	50        // periodo base in millisecondi
unsigned long precm=0;
//fine variabili e costanti dello schedulatore
byte in;
int led1=13; // led associato alle porte
int led2=12;
int tasto=2;
int count; // indica quale led si spegne e poi il successivo che si accende quando lo incrementiamo
bool stato=0;// sono le variabili globali del toggle stato indica lo stato del toggle se acceso o spento che poi viene copiato sul led con digitalwrite
int precval=0;//  e precval indica il valore precedente del tasto se premuto è 1 altrimenti 0

//switch che si attiva sul fronte di salita
int switchH(int val){
	int changed;
	if((val==HIGH)&&(precval==LOW)){
		changed=HIGH;
	}else{
		changed=LOW;
		}
	precval=val;
	return changed;
}

void setup() 
{ 
  pinMode(led1,OUTPUT);
  pinMode(led2,OUTPUT);
  pinMode(tasto,INPUT);
  digitalWrite(led1,LOW); // nel pulldown è LOW
  digitalWrite(led2,LOW);
  count=0;
}

void loop() 
{
	if((millis()-precm) > tbase) //schedulatore con funzione di antirimbalzo (legge ogni 50 mSec)
	{
		precm = millis(); 
		
		//legge valore attuale dell'ingresso
		in=digitalRead(tasto);
		//valuto se con il valore attuale si è su un fronte di salita (pressione tasto)
		if(switchH(in)==HIGH){
			//se si, aggiorno il contatore di numero tasti accessi
			count++;
			if(count==10)
			{
				digitalWrite(led1,HIGH);
			}
			else if(count==20)
			{
				digitalWrite(led1,LOW);
				digitalWrite(led2,HIGH);
			}
			else if(count==30)
			{
				digitalWrite(led1,LOW);
				digitalWrite(led2,LOW);
				count=0;
			}
		}
	}
}
```

Simulazione su Arduino con Tinkercad: https://www.tinkercad.com/embed/3qFE4pEpy8V?editbtn=1

## Esempi di blink insieme a pulsanti toggle antirimbalzo realizzati con tecniche di schedulazione diverse

La lettura di un fronte (di salita o di discesa) può essere effettuata con tutte le tecniche di schedulazione a disposizione (delay, protothread, thread, polling della millis e interrupts) ma non tutte hanno uguali caratteristiche di velocità ed efficienza. L'**appropriatezza** dell'una o dell'altra deriva dal **contesto di utilizzo**.

- Se il task in esecuzione nel ```loop()``` è **uno solo**, una **qualsiasi** delle tecniche precedenti garantisce una **adeguata responsività** ed inoltre **tutte** (comprese time tick e thread) possono essere interrotte, all'occorenza, da un **segnale di interrupt** per cui è preservata la possibilità di far intervenire processamenti a più **alta priorità** come quelli riconducibili a **dispositivi di sicurezza**.

- Se i task in esecuzione nel ```loop()``` sono **più di due** la tecnica dei **delay** nel loop è sicuramente la **meno responsiva** dato che un task per cominciare a processare i suoi ingressi deve prima attendere la fine del processamento del task precedente.

- Se si usano i **protothread** o i **thread** viene mantenuta la proprietà di intrinseca **semplicità** tipica della programmazione **lineare** basata su attese di tempo (**delay**) o attese su ingressi (**waitUntil**). La **responsività** degli ingressi viene sostanzialmente garantita in **ogni task** dato che ognuno ottiene periodicamente il controllo della CPU grazie al **prerilascio** forzato della stessa da parte degli altri task, dopo che è scaduto il **quanto** di tempo assegnato a ciascuno di essi. 

- Se si usano gli **interrupt** gli ingressi vengono trattati con la **massima priorità** possibile e vengono serviti **in cima** a quelli gestiti con tutte le altre tecniche di schedulazione. Questa circostanza, oltre a garantire la massima responsività (non si attende nessun quanto temporale), garantisce anche la **massima sicurezza** nella gestione di eleborazioni di segnali **critici** (guasti, allarmi, soglie di sicurezza). 

Non è consigliabile mettere```delay()``` o comunque codice lento, in una ISR che serve un interrupt di una porta, perchè tutti gli altri dispositivi (le altre porte come anche i timer HW) che utilizzano gli interrupt normalmente mettono le chiamate delle rispettive ISR una in coda all'altra, in attesa che venga il loro turno di essere servite dalla CPU (non è detto che siano abilitate le interruzioni annidate).

### **Schedulatore basato sui delay**

In questo caso, il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al loop di CPU **attuale** e **confrontandolo** con il valore del livello campionato in un momento diverso (dello stesso loop) stabilito mediante l'istruzione di attesa ```waitUntilInputLow()``.

L'**attesa** è spesa campionando continuamente un **ingresso** fino a che questo non **diventa LOW**. Quando ciò accade allora vuol dire che si è rilevato un **fronte di discesa** per cui, qualora **in futuro**, in un loop successivo, si determinasse sullo stesso ingresso un valore HIGH, allora si può essere certi di essere in presenza di un **fronte di salita**.  

Questa tecnica ha lo svantaggio presentare un certa dose di **interferenza temporale** nell'esecuzione dei vari task separarti per mezzo del ritardo ```delay()```. I task devono essere eseguiti **in sequenza** e inoltre sono concatenati, per cui l'esecuzione del task successivo non può cominciare se prima non termina quella del task corrente. Di fatto un task può rimanere **bloccato** e quindi non essere **responsivo** per un input da parte dell'utente, oppure può **non elaborare prontamente** l'uscita richiesta in un dato momento.

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
int led = 13;
byte pulsante =12;
byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
// utilizzare variabili globali è una maniera per ottenere
// che il valore di una variabile persista tra chiamate di funzione successive
// situazione che si verifica se la funzione è richiamata dentro il loop()

// attesa evento con tempo minimo di attesa
void waitUntilInputLow(int btn, unsigned t)
{
    do{
        while(digitalRead(btn) == HIGH){
            delay(t);
        }
        delay(t); // attesa fine rimbalzi del rilascio
    }while(digitalRead(btn) == HIGH); // rilascio confermato
}
  
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
}

// loop principale
void loop() {
	if(digitalRead(pulsante)==HIGH){			// se è alto c'è stato un fronte di salita
		stato = !stato; 				// impostazione dello stato del toggle
		waitUntilInputLow(pulsante,50);			// attendi finchè non c'è fronte di discesa
	}
	if (stato) {
		digitalWrite(led, !digitalRead(led));   	// inverti lo stato precedente del led
		delay(500);
	} else {
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
	}
}
```
Simulazione online su Arduino con Tinkercad del codice precedente: https://www.tinkercad.com/embed/cFhsDE3pyeH?editbtn=1

Simulazione online su Esp32 con Wowki del codice precedente: https://wokwi.com/projects/349322438385861202

### **Schedulatore basato su time ticks**

In questo caso, il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al loop di CPU **attuale** e **confrontandolo** con il valore del livello campionato al **loop precedente** (o a uno dei loop precedenti). Se il valore attuale è HIGH e quello precedente è LOW si è rilevato un **fronte di salita**, mentre se il valore attuale è LOW e quello precedente è HIGH si è rilevato un **fronte di discesa**.  

Pulsante toggle che realizza blink e  antirimbalzo realizzato con una **schedulazione ad eventi senza ritardi (time tick)**:
```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#define tbase    100       // periodo base in milliseconds
#define nstep    1000      // numero di fasi massimo di un periodo generico

unsigned long precm;
unsigned long step;
byte pari, val;
byte precval;
byte pulsante=12;
byte led = 13;
byte stato= LOW;	// variabile globale che memorizza lo stato del pulsante
			// utilizzare variabili globali è una maniera per ottenere
			// che il valore di una variabile persista tra chiamate di funzione successive
			// situazione che si verifica se la funzione è richiamata dentro il loop()

void setup()
{
  precm=0;
  step=0;
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  precval=LOW;
}

// loop principale
void loop()
{
  //metronomo
  if((millis()-precm) >= tbase){  	//se è passato un periodo tbase dal precedente periodo	
	precm = millis();             	//preparo il tic successivo azzerando il conteggio del tempo ad adesso

	step = (step + 1) % nstep;  	//conteggio circolare arriva al massimo a nstep-1
	
	// schedulazione degli eventi con periodicità tbase (funzione di antibounce per il digitalread a seguire)
	val = digitalRead(pulsante);		//pulsante collegato in pulldown
	//val = !digitalRead(pulsante);		//pulsante collegato in pullup
	if(precval==LOW && val==HIGH){ 		//rivelatore di fronte di salita
		stato = !stato; 		//impostazione dello stato del toggle	
	}
	precval=val;	

	// schedulazione degli eventi con periodicità 1 sec
	if(!(step%10)){     	//ogni secondo (vero ad ogni multiplo di 10)
		if(stato){      // valutazione dello stato del toggle
			digitalWrite(led,!digitalRead(led)); //stato alto: led blink
		}else{
			digitalWrite(led,LOW);		 //stato basso: led spento
		}
	}
  }
}
```
Simulazione online su Arduino con Tinkercad del codice precedente: https://www.tinkercad.com/embed/2wo4e7wLqr0?editbtn=1

Simulazione online su Esp32 con Wowki del codice precedente: https://wokwi.com/projects/348707844567073364

### **Schedulatore basato sul polling del tempo corrente get()**

In questo caso, il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al loop di CPU **attuale** e **confrontandolo** con il valore del livello campionato al **loop precedente** (o a uno dei loop precedenti). Se il valore attuale è HIGH e quello precedente è LOW si è rilevato un **fronte di salita**, mentre se il valore attuale è LOW e quello precedente è HIGH si è rilevato un **fronte di discesa**.  

Pulsante toggle che realizza blink e  antirimbalzo realizzato con una **schedulazione ad eventi senza ritardi (time tick)**:
```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include "urutils.h"
int led = 13;
byte pulsante =12;
#define DEBOUNCETIME 50
byte precval, val;
DiffTimer tmrblink;
DiffTimer tmrdebounce;
 
void setup() {
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  precval=LOW;
  tmrdebounce.start(); 
}

// loop principale
void loop() {
  if(tmrdebounce.get() > DEBOUNCETIME){  	
    tmrdebounce.reset();   

    val = digitalRead(pulsante);		
    if(precval==LOW && val==HIGH){ 		//rivelatore di fronte di salita
      tmrblink.toggle();		
    }
    precval=val;	
  }
  if (tmrblink.get() > 500) {
    digitalWrite(led, !digitalRead(led));
    tmrblink.reset();
  }
  if (!tmrblink.timerState) {
    digitalWrite(led, LOW);  // blink disattivato: led spento
  }
  delay(10);
}

```
Simulazione online su Esp32 con Wowki del codice precedente: https://wokwi.com/projects/388292295134772225

### **Schedulatore basato su protothreads**

In questo caso, il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al loop di CPU **attuale** e **confrontandolo** con il valore del livello campionato **nello stesso loop** ma in un momento diverso stabilito mediante un istruzione ```WAIT_UNTIL()```. La funzione, di fatto, esegue un **blocco** del protothread corrente in **"attesa"** della asserzione di una certa **condizione**, senza bloccare l'esecuzione degli altri protothread. L'**attesa** è spesa campionando continuamente un **ingresso** fino a che questo non **diventa LOW**. Quando ciò accade allora vuol dire che si è rilevato un **fronte di discesa** per cui, qualora **in futuro**, in un loop successivo, si determinasse sullo stesso ingresso un valore HIGH, allora si può essere certi di essere in presenza di un **fronte di salita**.  

Pulsante toggle che realizza blink e  antirimbalzo realizzato con una **schedulazione sequenziale con i ritardi** emulati tramite **protothreads** (per una spiegazione dettagliata dei protothread si rimanda a [schedulazione con i protothread](protothreadsched.md)):
```C++
#define LC_INIT(lc)
struct pt { unsigned short lc; };
#define PT_THREAD(name_args)  char name_args
#define PT_BEGIN(pt)          switch(pt->lc) { case 0:
#define PT_WAIT_UNTIL(pt, c)  pt->lc = __LINE__; case __LINE__: \
                              if(!(c)) return 0
#define PT_END(pt)            } pt->lc = 0; return 2
#define PT_INIT(pt)   LC_INIT((pt)->lc)
#define PT_SLEEP(pt, delay) \
{ \
  do { \
    static unsigned long protothreads_sleep; \
    protothreads_sleep = millis(); \
    PT_WAIT_UNTIL(pt, millis() - protothreads_sleep > delay); \
  } while(false); \
}
#define PT_EXITED  2
#define PT_SCHEDULE(f) ((f) < PT_EXITED)
#define PT_YIELD(pt) PT_SLEEP(pt, 0)
//-----------------------------------------------------------------------------------------------------------
// se si usa questa libreria al posto delle macro sopra, togliere il commento iniziale all'include 
// e commentare le macro sopra
//#include "protothreads.h"
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
byte led = 13;
byte pulsante =2;
byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
// utilizzare variabili globali è una maniera per ottenere
// che il valore di una variabile persista tra chiamate di funzione successive
// situazione che si verifica se la funzione è richiamata dentro il loop()

// definizione protothread del pulsante
pt ptBtn;
int btnThread(struct pt* pt) {
  PT_BEGIN(pt);

  // Loop del protothread
  while(true) {
	if(digitalRead(pulsante)==HIGH){		// se è alto c'è stato un fronte di salita
		stato = !(stato); 	// impostazione dello stato del toggle
		PT_SLEEP(pt, 50);		// antirimbalzo
		do{
			PT_WAIT_UNTIL(pt, digitalRead(pulsante)==LOW);	// attendi fino al prossimo fronte di discesa
			PT_SLEEP(pt, 50);		// antirimbalzo del rilascio
		}while(digitalRead(pulsante)==HIGH);	// rilascio confermato
	}
	PT_YIELD(pt);
  }
  PT_END(pt);
}

// definizione protothread del lampeggio
pt ptBlink;
int blinkThread(struct pt* pt) {
  PT_BEGIN(pt);

  // Loop del protothread
  while(true) {
	if (stato) {
		digitalWrite(led, HIGH);   	// turn the LED on (HIGH is the voltage level)
		PT_SLEEP(pt, 1000);
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
		PT_SLEEP(pt, 1000);
	} else {
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
		PT_YIELD(pt);
	}
  }
  PT_END(pt);
}

void setup()
{
	PT_INIT(&ptBtn);
	PT_INIT(&ptBlink);
	pinMode(led, OUTPUT);
	pinMode(pulsante, INPUT);
}

// loop principale
void loop()
{
	PT_SCHEDULE(btnThread(&ptBtn)); 	// esecuzione schedulatore protothreads
	PT_SCHEDULE(blinkThread(&ptBlink)); 	// esecuzione schedulatore protothreads
}
```

Simulazione online su Arduino con Tinkercad del codice precedente: https://www.tinkercad.com/embed/0cAN5RGK8cB?editbtn=1

Simulazione online su Esp32 con Wowki del codice precedente https://wokwi.com/projects/348833702098240083

### **Schedulatore basato su threads**

In questo caso, il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al loop di CPU **attuale** e **confrontandolo** con il valore del livello campionato **nello stesso loop** ma in un momento diverso stabilito mediante un istruzione ```waitUntilInputLow()```. La funzione, di fatto, esegue un **blocco** del **thread** corrente in **"attesa"**  della soddisfazione di una certa **condizione**, senza bloccare l'esecuzione degli altri thread. L'**attesa** è spesa campionando continuamente un **ingresso** fino a che questo non **diventa LOW**. Quando ciò accade allora vuol dire che si è rilevato un **fronte di discesa** per cui, qualora **in futuro**, in un loop successivo, si determinasse sullo stesso ingresso un valore HIGH, allora si può essere certi di essere in presenza di un **fronte di salita**. 

La funzione 
```C++
// attesa evento con tempo minimo di attesa
void waitUntilInputLow(int btn, unsigned t)
{
    do{
        while(digitalRead(btn) == HIGH){
            delay(t);
        }
        delay(t); // attesa fine rimbalzi del rilascio
    }while(digitalRead(btn) == HIGH); // rilascio confermato
}
```
realizza una funzione di **wait su condizione** che ritarda il thread corrente di un delay() prefissato al  termine del quale ricalcola l'ingresso. L'operazione viene ripetuta fin tanto che la condizione attesa non è asserita. Si tratta di una funzione utile per due **scopi**:
- **debouncing** software dell'ingresso digitale
- determinazione del **fronte di discesa** di un ingresso digitale

Di seguito è riportata la gestione di un pulsante toggle che realizza blink e  antirimbalzo realizzato con una **schedulazione sequenziale con i ritardi** reali all'interno di **threads**. La libreria usata è quella standard **phthread** che non è supportata nativamente da ESP32 ma solo indirettamente tramite l'**inclusione** di una libreria di **terze parti** che implementa pthreads **sopra** le API FreeRTOS esistenti:

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include <pthread.h> //libreria di tipo preemptive
pthread_t t1;
pthread_t t2;
int delayTime ;
int led = 13;
byte pulsante =12;
byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
// utilizzare variabili globali è una maniera per ottenere
// che il valore di una variabile persista tra chiamate di funzione successive
// situazione che si verifica se la funzione è richiamata dentro il loop()

// attesa evento con tempo minimo di attesa
void waitUntilInputLow(int btn, unsigned t)
{
    do{
        while(digitalRead(btn) == HIGH){
            delay(t);
        }
        delay(t); // attesa fine rimbalzi del rilascio
    }while(digitalRead(btn) == HIGH); // rilascio confermato
}

void * btnThread(void * d)
{
    int time;
    time = (int) d;
    while(true){   			                                // Loop del thread
        if(digitalRead(pulsante)==HIGH){			        // se è alto c'è stato un fronte di salita
            stato = !stato; 	                            // impostazione dello stato del toggle
            waitUntilInputLow(pulsante,time);		// attendi finchè non c'è fronte di discesa
        }
        delay(10); 					// equivale a yeld() (10 per le simulazioni 0 in HW)
    }
}

void * blinkThread(void * d)
{
    int time;
    time = (int) d;
    while(true){    				// Loop del thread	
	if (stato) {
		digitalWrite(led, !digitalRead(led));
		delay(time);
	} else {
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
		delay(10); 			// equivale a yeld() (10 per le simulazioni 0 in HW)
	}
    }
    return NULL;
}

void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  delayTime = 50;
  if (pthread_create(&t1, NULL, btnThread, (void *)delayTime)) {
         Serial.println("Errore crezione btnThread");
  }
  delayTime = 500;
  if (pthread_create(&t2, NULL, blinkThread, (void *)delayTime)) {
         Serial.println("Errore crezione blinkThread");
  } 
}

void loop() {
 delay(10); // this speeds up the simulation
	
}
```
Simulazione online del codice precedente https://wokwi.com/projects/348523574025257556

Pulsante toggle che realizza blink e  antirimbalzo realizzato con una **schedulazione sequenziale con i ritardi** reali all'interno di **threads** su **core diversi**. La libreria usata è quella nativa dello ESP32 che implementa dalla fabbrica un **middleware RTOS** per cui non è necessario **includere** nessuna libreria esterna (per una spiegazione dettagliata dei thread si rimanda a [schedulatore di compiti basato sui thread](threadsched.md)):

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
static uint8_t taskCore0 = 0;
static uint8_t taskCore1 = 1;
int led = 13;
byte pulsante =12;
byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
// utilizzare variabili globali è una maniera per ottenere
// che il valore di una variabile persista tra chiamate di funzione successive
// situazione che si verifica se la funzione è richiamata dentro il loop()

// attesa evento con tempo minimo di attesa
void waitUntilInputLow(int btn, unsigned t)
{
    do{
        while(digitalRead(btn) == HIGH){
            delay(t);
        }
        delay(t); // attesa fine rimbalzi del rilascio
    }while(digitalRead(btn) == HIGH); // rilascio confermato
}
 
void btnThread(void * d){
	String taskMessage = "Task running on core ";
    	taskMessage = taskMessage + xPortGetCoreID();
	
	// Loop del thread
	while(true){
		if(digitalRead(pulsante)==HIGH){			// se è alto c'è stato un fronte di salita
			stato = !stato; 				// impostazione dello stato del toggle
			waitUntilInputLow(pulsante,50);			// attendi finchè non c'è fronte di discesa
		}
		delay(10); 						// equivale a yeld() (10 per le simulazioni 0 in HW)
	}
}

void blinkThread(void * d){
	String taskMessage = "Task running on core ";
    	taskMessage = taskMessage + xPortGetCoreID();
	
	// Loop del thread
	while(true){
		if (stato) {
			digitalWrite(led, HIGH);   	// turn the LED on (HIGH is the voltage level)
			delay(500);
			digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
			delay(500);
		} else {
			digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
			delay(10); 			// equivale a yeld() (10 per le simulazioni 0 in HW)
		}
	}
}
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  
  Serial.print("Starting to create task on core ");
  Serial.println(taskCore0);
  xTaskCreatePinnedToCore(
		blinkThread,   /* Function to implement the task */
		"blinkThread", /* Name of the task */
		10000,      /* Stack size in words */
		NULL,       /* Task input parameter */
		0,          /* Priority of the task */
		NULL,       /* Task handle. */
		taskCore0);  /* Core where the task should run */
   Serial.println("Task created...");
   delay(500);
   Serial.print("Starting to create task on core ");
   Serial.println(taskCore1);
   xTaskCreatePinnedToCore(
		btnThread,   /* Function to implement the task */
		"btnThread", /* Name of the task */
		10000,      /* Stack size in words */
		NULL,       /* Task input parameter */
		0,          /* Priority of the task */
		NULL,       /* Task handle. */
		taskCore1);  /* Core where the task should run */
  Serial.println("Task created...");
}

// loop principale
void loop() {
	delay(10);
}
```
Simulazione online del codice precedente https://wokwi.com/projects/348705487464694356

**FreeRTOS** è un **SO per sistemi embedded** molto usato e dalle buone prestazioni che però, per l'utilizzo dei thread, espone delle **API proprietarie** che non possono essere usate su sistemi diversi da FreeRTOS. Per i thread è stato sviluppato da anni lo **standard POSIX** detto **phthread** che definisce in maniera **uniforme**, per **i sistemi** (Linux, Microsoft) e per i **linguaggi** (C, C++) ad esso aderenti, una serie di API che rendono il codice che contiene la programmazione dei thread molto **più portabile**.

<img src="img/interruptPulsante.jpg" alt="alt text" width="1200">

### **Pulsante toggle basato su interrupts e debounce nella ISR**

Per una discussione generale sugli interrupt si rimanda a [interrupt](indexinterrupts.md).

Il **funzionamento** è agevolmente comprensibile alla luce delle seguenti considerazioni:
- L'**interrupt** è attivo su **un solo fronte**. 
- Al momento del **primo bounce in rising** del pulsante la condizione ```debtimer.get() > DEBOUNCETIMERISE``` è **sempre vera** (per cui il flag ```stato``` commuta immediatamente) perchè, dato che la funzione reset() del timer era stata eseguita molto tempo prima (al momento del rilascio del pulsante da parte dell'utente), il tempo attuale misurato dalla ```get()``` è molto più grande di un timeout. I bounce successivi al primo, in rising non possono più accadere (pulsante disarmato) dato che adesso l'attachInterrupt è impostata in FALLING, se in falling sono filtrati dal timer impostato nella callback ```debounceFall()``` che, sebbene diversa, viene chiamata temporalmente molto vicina al ```reset()``` di quella in rising precedente.
- Al momento del **primo bounce in falling** del pulsante la condizione ```debtimer.get() > DEBOUNCETIMEFALL``` è **sempre vera** (per cui il flag ```stato``` commuta immediatamente) perchè, dato che la funzione reset() del timer era stata eseguita molto tempo prima (al momento della pressione del pulsante da parte dell'utente), il tempo attuale misurato dalla ```get()``` è molto più grande di un timeout. I bounce successivi al primo, in falling non possono più accadere dato che adesso l'attachInterrupt è impostata in RISING (pulsante riarmato), se in rising sono filtrati dal timer impostato nella callback ```debounceRise()``` che, sebbene diversa, viene chiamata temporalmente molto vicina al ```reset()``` di quella in falling precedente.
  
Un esempio con l'**attuazione nel loop** del task di accnesione/spegnimento potrebbe essere:

```C++
#include "urutils.h"
const unsigned long DEBOUNCETIMERISE = 50;
const unsigned long DEBOUNCETIMEFALL = 50;
const byte ENGINE = 13;
const byte BUTTONPIN = 12;
volatile bool stato = false;
volatile int count1 = 0;
DiffTimer debtimer;

void debounceRise() {
  if (debtimer.get() > DEBOUNCETIMERISE) {// al primo bounce (in rise o in fall) è sempre vero!
    Serial.println(count1);
    count1 = 0;
    stato = !stato; // logica da attivare sul fronte (toggle)
    Serial.println("I have catched a RISE");
    attachInterrupt(digitalPinToInterrupt(BUTTONPIN), debounceFall, FALLING);// disarmo il pulsante!
    debtimer.reset();// ogni tipo di fronte resetta il timer
  } else {
    count1++;
  }
}

void debounceFall() {
  if (debtimer.get() > DEBOUNCETIMEFALL) {// al primo bounce (in rise o in fall) è sempre vero!
    Serial.println(count1);
    count1 = 0;
    Serial.println("I have catched a FALL");
    attachInterrupt(digitalPinToInterrupt(BUTTONPIN), debounceRise, RISING);// riarmo il pulsante!
    debtimer.reset();// ogni tipo di fronte resetta il timer
  } else {
    count1++;
  }
}

void setup ()
{
  Serial.begin(115200);
  pinMode(BUTTONPIN, INPUT);
  pinMode(ENGINE, OUTPUT);  	  // so we can update the LED
  digitalWrite(ENGINE, LOW);
  // attach interrupt handler
  debtimer.start();
  attachInterrupt(digitalPinToInterrupt(BUTTONPIN), debounceRise, RISING);
}  // end of setup

void loop ()
{
  //Serial.println(pressed);
  if (stato) {
    digitalWrite(ENGINE, HIGH);
  } else {
    digitalWrite(ENGINE, LOW);
  }
  delay(10);
}
```

Le variabili **condivise** tra una ISR e il loop() andrebbero protette, da accessi **paralleli** e concorrenti da parte di entrambe, tramite delle **corse critiche** che rendano l'accesso **strettamente sequenziale**. Inoltre le variabili condivise devono sempre essere dichiarate con il qualificatore ```volatile``` per forzarne la modifica istantanea anche sui registri della CPU. 

Gli **accessi paralleli** non sono un problema quando le **istruzioni** sono **atomiche**, cioè non interrompibili. Le istruzioni atomiche o sono eseguite per intero o non sono eseguite affatto. In questo caso gli **accessi**, sia in lettura che in scrittura, sono in realtà, a basso livello, **intrinsecamente sequenziali**.

Nei microcontrollori attuali, in genere **nessuna istruzione** gode della proprietà di essere **atomica** con una sola eccezione per la lettura e scrittura delle **variabili ad 8 bit**. Per le variabili codificate con **8 bit** l'accesso a basso livello (linguaggio macchina) è intrinsecamente garantito essere **atomico**. Per queste variabili rimane comunque la necessita dell'uso del qualificatore ```volatile```.

Le **modifiche** a valori con codifiche **maggiori di 8 bit** sono in genere **non atomiche**, pertanto le variabili a 16 o 32 bit andrebbero gestite con gli interrupt disabilitati (sezione critica). Tuttavia, gli interrupt vengono disabilitati di default durante una routine di servizio di interrupt, quindi, non potendo verificarsi il danneggiamento di una variabile multibyte in una ISR, le **sezioni critiche** vanno inserite soltanto nel ```loop()```.

Le variabili **condivise** tra ISR e loop() e **8 bit** sono ```stato``` e ```count1``` che sono state semplicemente dichiarate come ```volatile``` senza sezioni critiche su di essa.

Le chiamate a ```Serial.println()``` dentro le ISR servono solo per il debug: in un programma vero vanno tolte, perché una ISR deve essere breve.

**Limite.** Un'interruzione breve del contatto mentre il pulsante è tenuto premuto (contatto usurato, filo che si muove, disturbo) viene accettata come fronte di discesa. A quel punto l'interrupt è armato sul fronte di salita, e i rimbalzi del rilascio vero vengono presi per una nuova pressione. Con un pulsante in buone condizioni non succede; altrimenti conviene un interrupt su entrambi i fronti (```CHANGE```) che registri l'istante di ogni fronte e consideri il pulsante rilasciato solo dopo 50 msec senza fronti.

- Simulazione online su ESP32 di una del codice precedente con Wowki: https://wokwi.com/projects/388638737495929857
- Simulazione online su ESP32 di una del codice precedente con Wowki: https://wokwi.com/projects/382727697232370689

### **Pulsante toggle basato su interrupts e timer debounce SW nel loop()**

Per una discussione generale sugli interrupt si rimanda a [interrupt](indexinterrupts.md).

All'**ingresso** di una **porta digitale**, per ottenere la rilevazione **sicura** (senza rimbalzi) del solo **fronte di salita** è stata usata la **combinazione** di due tecniche di schedulazione:
- una **asincrona** (una ISR), non governata dal sistema, ma da un segnale di **interrupt** in ingresso proveniente dall'**esterno**, per la determinazione istantanea (o quasi) del suo fronte di salita per poter elaborare la risposta il più vicino possibile all'evento che la ha causata.
- una **sincrona** (un polling), gestita dal sistema tramite un il polling della funzione millis(), per la realizzazione della funzione di debouncing (antirimbalzo) del segnale in ingresso.

Il **rilevatore dei fronti** è realizzato **campionando** il valore del livello al momento dell'arrivo del segnale di interrupt e **confrontandolo** con il valore del livello letto periodicamente nel ```loop()``` dalla funzione ```waitUntilInputChange()```. La ISR, al primo fronte di salita, esegue il toggle e si disarma; la funzione riarma l'interrupt solo quando il pulsante è rilasciato da più di ```DEBOUNCETIME``` msec **senza interruzioni**: ogni lettura del livello alto, compresi i rimbalzi, fa ripartire il conteggio. Il ```loop()``` deve quindi girare più spesso di ```DEBOUNCETIME``` msec.

Pur utilizzando gli interrupt, l'efficacia del codice precedente in termini di velocità e responsività è limitata dalla **componente nel loop()** del meccanismo che purtroppo è sensibile ai ritardi di esecuzione. I **ritardi** possono essere introdotti da istruzioni delay() o da blocchi di istruzioni troppo lente. E'probabilmente una realizzazione **poco pratica**, soprattutto per **dispositivi di sicurezza**, perchè **la velocità** degli interrupts potrebbe essere vanificata dalla potenziale **lentezza** del polling del flag. 

Una realizzazione di interrupt con debouncing SW che garantisce un intervento immediato è riportata in: [interruttore di sicurezza SW](intpulsante.md#**PULSANTE-DI-SICUREZZA-CON-DEBOUNCER-BASATO-SU-TIMER-SW-(POLLING)**)

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
int led = 13;
byte pulsante =12;
volatile byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
unsigned long lastintTime = 0; // ultima lettura "premuto" (usata solo nel loop)
bool started = false;
volatile bool pressed;
#define DEBOUNCETIME 50

void switchPressed ();

void riarma()
{
#ifdef EIFR
    EIFR = bit(digitalPinToInterrupt(pulsante)); // solo AVR: cancella i fronti rimasti in sospeso
#endif
    attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING );
}
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  pressed = false;
  riarma();
}

// Interrupt Service Routine (ISR)
void switchPressed ()
{
    pressed = true; // disarmo del pulsante e riarmo del timer
    detachInterrupt(digitalPinToInterrupt(pulsante));
    stato = !stato; // logica da attivare sul fronte (toggle)
}  // end of switchPressed

void waitUntilInputChange()
{
    if(pressed){ 
      if(!started){
        started = true;// avvia il timer alla prima di molte chiamate consecutive
        lastintTime = millis();
      }
      if(digitalRead(pulsante) == HIGH){
        lastintTime = millis();// ancora premuto (o rimbalzo): il conteggio riparte
      }else if(millis() - lastintTime > DEBOUNCETIME){
        pressed = false; // riarmo del pulsante
        started = false; // disarmo del timer
        riarma();
        Serial.println("riarmo interrupts timer");
      }
    }
}
// loop principale
void loop() {
	waitUntilInputChange();
	digitalWrite(led,stato);   	// inverti lo stato precedente del led
  delay(10);
}
```

Le variabili **condivise** tra una ISR e il loop() andrebbero protette da accessi **paralleli** da parte di quellew due funzioni tramite delle **corse critiche** che rendano l'accesso **strettamente sequenziale**. Inoltre le variabili condivise devono sempre essere dichiarate con il qualificatore ```volatile``` per forzarne la modifica istantanea anche sui registri della CPU. 

Gli **accessi paralleli** non sono un problema quando le **istruzioni** sono **atomiche**, cioè non interrompibili. Le istruzioni atomiche o sono eseguite per intero o non sono eseguite affatto. In questo caso gli **accessi**, sia in lettura che in scrittura, sono in realtà, a basso livello, **intrinsecamente sequenziali**.

Nei microcontrollori attuali, in genere **nessuna istruzione** gode della proprietà di essere **atomica** con una sola eccezione per la lettura e scrittura delle **variabili ad 8 bit**. Per le variabili codificate con **8 bit** l'accesso a basso livello (linguaggio macchina) è intrinsecamente garantito essere **atomico**. Per queste variabili rimane comunque la necessita dell'uso del qualificatore ```volatile```.

Le **modifiche** a valori con codifiche **maggiori di 8 bit** sono in genere **non atomiche**, pertanto le variabili a 16 o 32 bit andrebbero gestite con gli interrupt disabilitati (sezione critica). Tuttavia, gli interrupt vengono disabilitati di default durante una routine di servizio di interrupt, quindi, non potendo verificarsi il danneggiamento di una variabile multibyte in una ISR, le **sezioni critiche** vanno inserite soltanto nel ```loop()```.

Le variabili **condivise** tra ISR e loop() e **8 bit** sono ```pressed``` e ```stato```, che sono state semplicemente dichiarate come ```volatile``` senza sezioni critiche su di esse.

La variabile a **32 bit** ```lastintTime``` non è condivisa: è scritta e letta solo nel ```loop()```, quindi non le servono né ```volatile``` né una sezione critica.

Su Arduino Uno il pulsante deve stare su un pin con interrupt (2 o 3). Prima di riarmare, ```riarma()``` cancella i fronti memorizzati mentre l'interrupt era disarmato: senza, un rimbalzo del rilascio farebbe scattare subito la ISR.

Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/388450490165203969

Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/350016534055223891

### **Schedulatore toggle basato su interrupts e timer debounce SW get() nel loop**

```C++
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
#include "urutils.h"
int led = 13;
byte pulsante =12;
volatile byte stato= LOW;  // variabile globale che memorizza lo stato del pulsante
volatile bool pressed;
#define DEBOUNCETIME 50
DiffTimer debounce;
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING );  
  pressed = false;
}

// Interrupt Service Routine (ISR)
void switchPressed ()// si attiva sul fronte di salita
{
    if(!pressed){ // intervento immediato ma sul primo fronte di salita soltanto (causa disarmo pulsante)
        pressed = true;// disarmo del pulsante e riarmo del timer di debouncing
        stato = !stato;// logica da attivare sul fronte (toggle)
    }
}  // end of switchPressed

void waitUntilInputChange()
{
    if (pressed){ 
      debounce.start();// avvia il timer alla prima di molte chiamate consecutive
      if(digitalRead(pulsante) == HIGH){
        debounce.reset();// ancora premuto (o rimbalzo): il conteggio riparte
      }else if(debounce.get() > DEBOUNCETIME){
        pressed = false; // riarmo del pulsante e disarmo del timer di debouncing
        debounce.stop();
        debounce.reset();
      }
    }
}
// loop principale
void loop() {
	waitUntilInputChange();
	digitalWrite(led, stato);   	// inverti lo stato precedente del led
  delay(10);
}
```

Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/388481409829351425


Variante che disarma gli interrupt spuri fino al rilascio del pulsante: 

```C++
#include "urutils.h"
int led = 13;
int pulsante =12;
volatile bool stato = false;  // variabile globale che memorizza lo stato del pulsante
volatile bool pressed;
#define DEBOUNCETIME 50
DiffTimer debounce;  // timer di conferma del rilascio

void switchPressed ();

void riarma()
{
#ifdef EIFR
  EIFR = bit(digitalPinToInterrupt(pulsante)); // solo AVR: cancella i fronti rimasti in sospeso
#endif
  attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING );
}
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  // disarma il timer 
  pressed = false;
  // arma l'interrupt
  riarma();
}

// Interrupt Service Routine (ISR)
void switchPressed ()
{
  if(!pressed){// evita detach durante un attach nel loop
    // disarma l'interrupt
    detachInterrupt(digitalPinToInterrupt(pulsante));
    // arma il timer
    pressed = true; 
  }
}  // end of switchPressed

// loop principale
void loop() {
  if(pressed){// fronte di salita
    debounce.start(); // attiva il timer al primo giro dopo l'interrupt (no-op se già attivo)
    // non bloccante: vero una sola volta, dopo 100 ms di LOW continuo
    if(waitUntilInputLowNB(debounce, pulsante, 100)){
      // fronte di discesa: rilascio confermato
      stato = !stato; // logica da attivare sul fronte (toggle)
      pressed = false; // disarma il timer
      // riarma l'interrupt
      riarma();
    }
  }
  digitalWrite(led, stato);   	// inverti lo stato precedente del led
  delay(10);
}
```

Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/390288516762524673

### **Pulsante toggle basato su interrupts e timer HW**

Per una discussione generale sugli interrupt si rimanda a [interrupt](indexinterrupts.md).

All'**ingresso** di una **porta digitale** viene associata una callback che viene invocata alla ricezione di un segnale di interrupt attivo su entrambi i fronti. Il fronte di salita, **selezionato** prendendo solo i valori HIGH, potrebbe essere rilevato molte volte consecutivamente a causa del fenomeno dei rimbalzi. Per evitare la rilevazione dei **fronti spuri** viene realizzata la disabilitazione della loro rilevazione asserendo il **flag di disabilitazione** ```pressed``` alla ricezione del **primo fronte**, contemporaneamente viene avviato, in modalità one shot, il timer per la rilevazione del fronte di discesa, fissando un tempo congruo di almeno 50 msec affinchè sia data il tempo al transitorio dei rimbalzi di estinguersi completamente.

Allo scadere del timeout viene eseguita la callback ```waitUntilInputLow()``` all'interno della ISR del timer. La funzione esegue una nuova lettura del valore della porta:
- se è **HIGH** allora deduce che il pulsante è **ancora premuto** e decide di aspettare ancora altri 50 msec riavviando il timer di rilevazione del fronte di discesa
- se è **LOW** allora deduce che il pulsante è **stato rilasciato** e programma, dopo altri 50 msec, il riarmo del pulsante (disasserendo il flag di disabilitazione ```pressed```): così i rimbalzi del rilascio, che arrivano subito dopo, non vengono presi per una nuova pressione.

La funzione di **debouncing** è garantita introducendo un **tempo minimo** di attesa tra un campionamento e l'altro.

Per mantenere la ISR chiamante il più veloce possibile, viene spostato nel ```loop()```  l'algoritmo di blink basato sui ```delay()```, dove può fare il suo lavoro industurbato essendo l'unico task (suscettibile ai ritardi) presente. 

Le attese sono tutte **non bloccanti** e realizzate tramite un timer HW che adopera esso stesso gli **interrupt** per richiamare la funzione di servizio (callback) da eseguire allo scadere del **timeout**. Il timer, utilizzando gli interrupt, è in grado di intervenire in tempo in **tutte le situazioni**, eventualmente anche interrompendo l'esecuzione di eventuale codice che impegnasse intensamente il loop(). Si tratta sicuramente di una realizzazione che, avendo la massima efficacia possibile in tutte le situazioni, si presta alla realizzazione di **dispositivi di sicurezza**.

```C++
#include <Ticker.h>
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
int led = 13;
byte pulsante =12;
volatile unsigned short numberOfButtonInterrupts = 0;
volatile bool pressed;
volatile bool stato;
#define DEBOUNCETIME 50
Ticker debounceTicker;

void waitUntilInputLow();
void riarma();
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING);
  numberOfButtonInterrupts = 0;
  pressed = false;
  stato = false;
}

void switchPressed ()// si attiva sul fronte di salita
{
  numberOfButtonInterrupts++; // contatore rimbalzi
  if(!pressed){ // legge immediatamente il primo fronte ma poi si disarma il pulsante
    pressed = true; // disarmo del pulsante e riarmo del timer di debouncing
    debounceTicker.once_ms(DEBOUNCETIME, waitUntilInputLow);  
    stato = !stato; 	  // logica da attivare sul fronte (toggle) 
  }
}  // end of switchPressed

void waitUntilInputLow()
{
    if (digitalRead(pulsante) == HIGH)// se il pulsante è ancora premuto
    { 
        Serial.print("Aspetto");
        Serial.print("HIT: "); Serial.println(numberOfButtonInterrupts);
        debounceTicker.once_ms(DEBOUNCETIME, waitUntilInputLow);  
    }else{
        Serial.print("DISCESA: riarmo fra 50 ms\n");
        debounceTicker.once_ms(DEBOUNCETIME, riarma); // riarmo dopo la fine dei rimbalzi del rilascio
    }
}

void riarma()
{
    Serial.print("HIT: "); Serial.println(numberOfButtonInterrupts);
    numberOfButtonInterrupts = 0; // reset del contatore
    pressed = false; // riarmo il pulsante
}

// loop principale
void loop() {
	if (stato) {
		digitalWrite(led, !digitalRead(led));   	// inverti lo stato precedente del led
		delay(500);
	} else {
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
    		delay(10);
	}
}
```

Le variabili **condivise** tra una ISR e il loop() andrebbero protette da accessi **paralleli** da parte di entrambe le funzioni tramite delle **corse critiche** che rendano l'accesso **strettamente sequenziale**. Inoltre le variabili condivise devono sempre essere dichiarate con il qualificatore ```volatile``` per forzarne la modifica istantanea anche sui registri della CPU. 

Gli **accessi paralleli** non sono un problema quando le **istruzioni** sono **atomiche**, cioè non interrompibili. Le istruzioni atomiche o sono eseguite per intero o non sono eseguite affatto. Nei microcontrollori attuali, in genere **nessuna istruzione** gode della proprietà di essere **atomica** con una sola eccezione per la lettura e scrittura delle **variabili ad 8 bit**.

Per le variabili codificate con **8 bit** l'accesso a basso livello (linguaggio macchina) è intrinsecamente garantito essere **atomico**. Per queste variabili rimane comunque la necessita dell'uso del qualificatore ```volatile```.

L'unica variabile **condivisa** tra ISR e loop() nel progetto è ```stato``` che è ad 8 bit ed è stata dichiarata come ```volatile```.
In questo caso gli **accessi**, sia in lettura che in scrittura, sono quindi, a basso livello, **intrinsecamente sequenziali**.

**Limite.** Il controllo ogni 50 msec legge il pin in un solo istante: se cade in un'interruzione breve del contatto a pulsante premuto, il pulsante viene considerato rilasciato e il rilascio vero diventa una pressione in più. Per evitarlo si può usare un interrupt su entrambi i fronti (```CHANGE```) che registri l'istante di ogni fronte, e considerare il pulsante rilasciato solo quando è basso e da più di 50 msec non ci sono fronti.

Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/350052113369268819

Variante semplificata e ottimizzata per eliminare gli interrupt spuri senza contarli:

```C++
#include <Ticker.h>
/*Alla pressione del pulsante si attiva o disattiva il lampeggo di un led*/
int led = 13;
byte pulsante =12;
volatile bool stato;
#define DEBOUNCETIME 50
Ticker debounceTicker;

void switchPressed ();
void waitUntilInputLow();
void riarma();
 
void setup() {
  Serial.begin(115200);
  pinMode(led, OUTPUT);
  pinMode(pulsante, INPUT);
  attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING );
  stato = false;
}

void switchPressed ()
{
  detachInterrupt(digitalPinToInterrupt(pulsante));
  debounceTicker.once_ms(DEBOUNCETIME, waitUntilInputLow);  
  stato = !stato; 	 // logica da attivare sul fronte (toggle)
}  // end of switchPressed

void waitUntilInputLow()
{
    if (digitalRead(pulsante) == HIGH)//se coincide con il valore di un polling
    { 
        Serial.print("Aspetto");
        debounceTicker.once_ms(DEBOUNCETIME, waitUntilInputLow);  
    }else{
        Serial.print("DISCESA: riarmo fra 50 ms\n");
        debounceTicker.once_ms(DEBOUNCETIME, riarma); // riarmo dopo la fine dei rimbalzi del rilascio
    }
}

void riarma()
{
    attachInterrupt(digitalPinToInterrupt(pulsante), switchPressed, RISING );
}

// loop principale
void loop() {
	if (stato) {
		digitalWrite(led, !digitalRead(led));   	// inverti lo stato precedente del led
		delay(500);
	} else {
		digitalWrite(led, LOW);    	// turn the LED off by making the voltage LOW
    		delay(10);
	}
}
```
Simulazione online su ESP32 del codice precedente con Wowki: https://wokwi.com/projects/390289622147259393

## Considerazioni finali: quale tecnica scegliere

**Il limite di fondo, comune a tutte le tecniche.** Ogni antirimbalzo stabilisce un tempo minimo, ad esempio 50 msec, oltre il quale un'apertura del contatto viene considerata un rilascio vero. Un disturbo che apre il contatto per più di quel tempo non si distingue da un rilascio breve: vale per il polling, per lo schedulatore e per gli interrupt. Nel seguito si dà per scontato che questo limite sia superato scegliendo un tempo adatto alla qualità del pulsante: abbastanza lungo da coprire i suoi rimbalzi e i suoi disturbi, abbastanza corto da non perdere le pressioni rapide.

**Il polling veloce con il timer che riparte è la tecnica più pronta fra quelle robuste ai rimbalzi.** (Contro uno spike a pulsante rilasciato serve invece il livello stabile, `changed()` o `Debouncer` di `urutils`.) È la versione in cui il ```loop()``` legge il pulsante a ogni giro e il timer riparte a ogni lettura "premuto" (```finePressione = millis()``` fuori dall'```if```):
- guarda il pulsante in continuazione: un disturbo breve a pulsante premuto viene visto di sicuro, ma fa solo ripartire il conteggio;
- il rilascio è accettato solo se il pin è rimasto basso per **tutto** il tempo di antirimbalzo: la decisione non dipende da dove cade il disturbo;
- la pressione è riconosciuta alla prima lettura alta, il rilascio dopo il tempo di antirimbalzo.

La condizione è che il ```loop()``` resti veloce: con ```delay()``` o funzioni lente le letture si diradano e il polling si comporta come uno schedulatore.

**Lo schedulatore (time tick)** legge il pulsante solo ogni ```TBASE```. È immune ai rimbalzi perché tra una lettura e l'altra non li vede, e per lo stesso motivo di solito non vede nemmeno i disturbi brevi a pulsante premuto; se però una lettura cade proprio dentro un disturbo, il toggle scatta due volte (la probabilità è circa la durata del disturbo divisa per ```TBASE```). Si può ridurre il rischio accettando un nuovo livello solo dopo N letture uguali consecutive: il tempo minimo di un rilascio vero diventa N × ```TBASE```. È un'approssimazione, con il campionamento rado, di ciò che il polling veloce fa con il campionamento continuo.

**Gli interrupt su entrambi i fronti** fanno la stessa cosa del polling veloce: vedono ogni fronte, rimbalzi e disturbi compresi, e fanno ripartire il conteggio del tempo di antirimbalzo. In più funzionano anche quando il ```loop()``` è lento: sono la scelta giusta quando il ciclo principale ha altro di pesante da fare.

>[Torna all'indice](indexpulsanti.md) >[versione in Python](togglepy.md)

