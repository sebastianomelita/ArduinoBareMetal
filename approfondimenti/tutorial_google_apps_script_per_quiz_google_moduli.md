# Tutorial: Creare un Quiz su Google Moduli con Google Apps Script

Questa guida spiega come utilizzare il codice **Google Apps Script (`FormApp`)** per generare automaticamente un modulo di verifica su Google Moduli (completo di sezioni, punteggi e risposte corrette preimpostate) in pochi secondi.

---

## Prerequisiti
* Un account Google (personale o Google Workspace for Education).
* Accesso a **Google Drive** e **Google Moduli**.

---

## Procedura passo-passo

### 1. Aprire l'editor di Google Apps Script
Hai due modi equivalenti per avviare l'editor:
1. **Accesso diretto:** vai su [script.google.com](https://script.google.com) e clicca sul pulsante **Nuovo progetto** in alto a sinistra.
2. **Da Google Moduli:** apri [forms.google.com](https://forms.google.com), crea un modulo vuoto, clicca sull'icona con i **tre puntini verticali** in alto a destra e seleziona **Apps Script**.

### 2. Inserire il codice dello script
1. Nell'editor che si apre, seleziona e **cancella tutto il codice predefinito** (es. `function myFunction() { ... }`).
2. Copia e incolla l'intero blocco di codice riportato nella sezione **Codice Google Apps Script** in fondo a questa guida.
3. Rinomina il progetto in alto a sinistra (ad esempio: `Generatore Quiz FEA FEQ`) e clicca sull'icona **Salva** (o premi `Ctrl + S`).

### 3. Eseguire lo script e concedere le autorizzazioni
1. Nella barra degli strumenti in alto, assicurati che nel menu a tendina delle funzioni sia selezionata `creaQuizFEAFEQ` e clicca su **Esegui**.
2. Al primo avvio comparirà la finestra *Autorizzazione necessaria*:
   * Clicca su **Rivedi autorizzazioni** e seleziona il tuo account Google.
   * Se compare l'avviso *"Google non ha verificato questa app"*, clicca su **Avanzate** e poi su **Apri [Nome Progetto] (non sicuro)** (è normale perché si tratta di uno script personale appena creato).
   * Clicca su **Consenti** per permettere allo script di creare il modulo nel tuo Drive.

### 4. Recuperare i link del Quiz
1. Attendi qualche secondo fino al termine dell'esecuzione.
2. Nella parte inferiore dello schermo si aprirà il pannello **Log di esecuzione**, dove troverai due link:
   * **Link modifica (docente):** per aprire il modulo in modalità modifica e controllare domande o impostazioni.
   * **Link compilazione (studenti):** il link diretto da condividere con la classe (su Google Classroom, registro elettronico o via email).
3. Il modulo sarà inoltre visibile automaticamente nella home page di [forms.google.com](https://forms.google.com) e nella cartella principale del tuo Google Drive.

---

## Come si crea e si personalizza la skill per generare quiz automatici

Oltre a utilizzare lo script pronto all'uso, è possibile automatizzare l'intero flusso didattico strutturando un prompt riutilizzabile (o una **skill** dedicata negli assistenti AI) che trasformi qualsiasi argomento del programma scolastico in un file eseguibile per Google Moduli.

### Principi di funzionamento
Per ottenere uno script affidabile e privo di errori di sintassi, la skill deve separare il lavoro in due fasi:
1. **Progettazione didattica (Anteprima):** definizione della struttura della verifica (titolo, descrizione, numero di sezioni, tipologia di domande a scelta multipla o risposta aperta, distrattori plausibili e griglia di valutazione).
2. **Compilazione del codice (`FormApp`):** traduzione rigorosa dei contenuti approvati in istruzioni JavaScript compatibili con le API ufficiali di Google Moduli (`FormApp.create`, `setIsQuiz(true)`, `addMultipleChoiceItem`, `setPoints`).

### Come personalizzare il quiz per altri argomenti
Puoi adattare facilmente questo modello a qualsiasi altra disciplina o modulo (es. *Reti e protocolli*, *Database SQL*, *Sicurezza informatica*, *Sistemi e Reti*):
* **Modifica dei punteggi:** cambia il valore all'interno di `.setPoints(1)` per pesare diversamente le domande più complesse.
* **Tipologia di quesiti:** oltre a `addMultipleChoiceItem()` (scelta multipla con una sola risposta esatta) e `addParagraphTextItem()` (risposta aperta), puoi usare `addCheckboxItem()` per domande a risposta multipla con più opzioni corrette.
* **Ordine casuale:** imposta `form.setShuffleQuestions(true)` se desideri mescolare automaticamente l'ordine delle domande per ogni studente (attenzione: in questo caso è consigliabile non usare interruzioni di pagina `addPageBreakItem()` o raccogliere nome e cognome solo tramite l'email istituzionale `setCollectEmail(true)`).

---

## Codice Google Apps Script (`FormApp`)

```javascript
function creaQuizFEAFEQ() {
  // Crea un nuovo Google Modulo e lo imposta come Quiz
  var form = FormApp.create('Verifica formativa: Firma Elettronica Avanzata (FEA) e Qualificata (FEQ) — 5ª ITI Informatica');
  form.setDescription(
    'Batteria di domande di verifica formativa su FEA e FEQ nel quadro del Regolamento eIDAS (UE n. 910/2014) e del CAD, ' +
    'con focus su requisiti tecnici, dispositivi, certificati qualificati ed efficacia probatoria.'
  );
  form.setIsQuiz(true);
  form.setCollectEmail(true);
  form.setShuffleQuestions(false);

  // Campi anagrafici iniziali (non valutati)
  form.addTextItem()
    .setTitle('Cognome e Nome')
    .setRequired(true);

  form.addTextItem()
    .setTitle('Classe')
    .setRequired(true);

  // =========================================================================
  // SEZIONE 1: Requisiti e caratteristiche della Firma Elettronica Avanzata (FEA)
  // =========================================================================
  form.addPageBreakItem()
    .setTitle('Sezione 1: Requisiti e caratteristiche della Firma Elettronica Avanzata (FEA)');

  // Domanda 1
  var q1 = form.addMultipleChoiceItem();
  q1.setTitle('1. Quali sono i requisiti che caratterizzano la Firma Elettronica Avanzata (FEA) ai sensi dell\'art. 26 del Regolamento eIDAS?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q1.createChoice('Connessione univoca al firmatario, identificazione certa, creazione con mezzi sotto il controllo esclusivo del firmatario e rilevabilità di eventuali modifiche successive', true),
      q1.createChoice('Uso obbligatorio di un token USB crittografico e marcatura temporale qualificata su ogni documento', false),
      q1.createChoice('Conservazione del documento su server pubblici e validazione tramite firma autografa scansionata', false),
      q1.createChoice('Esclusiva applicazione ai soli atti della Pubblica Amministrazione centrale', false)
    ]);

  // Domanda 2
  var q2 = form.addMultipleChoiceItem();
  q2.setTitle('2. Cosa significa che i dati di creazione della firma devono restare "sotto il controllo esclusivo del firmatario"?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q2.createChoice('Che il documento non può essere copiato su altri dispositivi dopo l\'invio', false),
      q2.createChoice('Che il firmatario deve poter governare in modo esclusivo lo strumento con cui genera la firma, senza che terzi possano apporla a sua insaputa', true),
      q2.createChoice('Che la chiave privata deve essere custodita in chiaro su un server condiviso dell\'azienda', false),
      q2.createChoice('Che la firma scade automaticamente dopo 24 ore dalla creazione', false)
    ]);

  // Domanda 3
  var q3 = form.addMultipleChoiceItem();
  q3.setTitle('3. Quale proprietà garantisce la "rilevabilità di ogni modifica successiva" sul documento firmato?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q3.createChoice('L\'impossibilità fisica di aprire il file con un editor di testo', false),
      q3.createChoice('La possibilità di accorgersi se il contenuto del documento è stato alterato dopo l\'apposizione della firma, tutelandone l\'integrità', true),
      q3.createChoice('La traduzione automatica del documento in formato PDF/A', false),
      q3.createChoice('La cifratura del nome del file nel filesystem', false)
    ]);

  // Domanda 4
  var q4 = form.addMultipleChoiceItem();
  q4.setTitle('4. Quali tra i seguenti esempi rientrano tipicamente nell\'ambito della Firma Elettronica Avanzata (FEA)?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q4.createChoice('Firma grafometrica su tablet, firma tramite OTP o soluzioni aziendali conformi alle regole tecniche', true),
      q4.createChoice('Firma digitale basata su certificato qualificato e dispositivo QSCD', false),
      q4.createChoice('Semplice invio di un\'email non autenticata con nome digitato in fondo al testo', false),
      q4.createChoice('Immagine JPEG della firma autografa incollata su un foglio Word', false)
    ]);

  // Domanda 5
  var q5 = form.addMultipleChoiceItem();
  q5.setTitle('5. Nell\'ordinamento italiano, quale efficacia probatoria ha in linea generale la FEA formata nel rispetto delle regole tecniche?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q5.createChoice('Valore di scrittura privata (art. 2702 del Codice Civile) nei rapporti e alle condizioni previste dalla normativa/accordo tra le parti', true),
      q5.createChoice('Valore di atto pubblico redatto da notaio in ogni contesto', false),
      q5.createChoice('Nessun valore giuridico in nessun caso', false),
      q5.createChoice('Valore superiore alla firma digitale qualificata', false)
    ]);

  // =========================================================================
  // SEZIONE 2: Firma Elettronica Qualificata (FEQ), dispositivi e certificati
  // =========================================================================
  form.addPageBreakItem()
    .setTitle('Sezione 2: Firma Elettronica Qualificata (FEQ), dispositivi e certificati');

  // Domanda 6
  var q6 = form.addMultipleChoiceItem();
  q6.setTitle('6. Che rapporto esiste tra Firma Elettronica Avanzata (FEA) e Firma Elettronica Qualificata (FEQ)?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q6.createChoice('La FEQ è una tipologia particolare di FEA che aggiunge requisiti stringenti su dispositivo di creazione e certificato qualificato', true),
      q6.createChoice('La FEA è valida solo all\'estero, mentre la FEQ è valida solo in Italia', false),
      q6.createChoice('Sono due concetti indipendenti che non condividono alcun requisito tecnico', false),
      q6.createChoice('La FEA richiede sempre un QTSP, mentre la FEQ non usa crittografia', false)
    ]);

  // Domanda 7
  var q7 = form.addMultipleChoiceItem();
  q7.setTitle('7. Quali sono i due elementi distintivi obbligatori della Firma Elettronica Qualificata (FEQ) rispetto a una FEA generica?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q7.createChoice('L\'uso di un dispositivo qualificato per la creazione della firma (QSCD) e un certificato qualificato per firme elettroniche rilasciato da un QTSP', true),
      q7.createChoice('L\'uso di una password alfanumerica di almeno 8 caratteri e un indirizzo PEC', false),
      q7.createChoice('La stampa cartacea del documento e la scansione a 300 DPI', false),
      q7.createChoice('L\'invio tramite protocollo FTP senza cifratura', false)
    ]);

  // Domanda 8
  var q8 = form.addMultipleChoiceItem();
  q8.setTitle('8. Chi rilascia il certificato qualificato necessario per una Firma Elettronica Qualificata?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q8.createChoice('Un prestatore di servizi fiduciari qualificato (QTSP), previa identificazione del titolare', true),
      q8.createChoice('L\'amministratore di rete dell\'azienda che riceve il documento', false),
      q8.createChoice('Qualsiasi utente tramite un tool open source locale', false),
      q8.createChoice('Il browser web durante la navigazione HTTPS', false)
    ]);

  // Domanda 9
  var q9 = form.addMultipleChoiceItem();
  q9.setTitle('9. Quale dispositivo può operare come dispositivo qualificato per la creazione di una firma (QSCD)?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q9.createChoice('Smart card, token USB crittografico o modulo HSM in firma remota configurato secondo i requisiti normativi', true),
      q9.createChoice('Un semplice foglio di calcolo o un file di testo', false),
      q9.createChoice('Una chiavetta USB priva di funzioni crittografiche protette', false),
      q9.createChoice('Un indirizzo IP statico assegnato dal router', false)
    ]);

  // Domanda 10
  var q10 = form.addMultipleChoiceItem();
  q10.setTitle('10. Qual è l\'efficacia giuridica della Firma Elettronica Qualificata secondo il Regolamento eIDAS (art. 25, comma 2)?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q10.createChoice('Ha effetto giuridico equivalente a quello di una firma autografa', true),
      q10.createChoice('Vale solo come promemoria interno senza valore probatorio', false),
      q10.createChoice('È valida solo se accompagnata da testimoni fisici', false),
      q10.createChoice('Ha valore inferiore alla scrittura privata non autenticata', false)
    ]);

  // =========================================================================
  // SEZIONE 3: Confronto applicativo e Domanda Aperta
  // =========================================================================
  form.addPageBreakItem()
    .setTitle('Sezione 3: Confronto applicativo e Domanda Aperta');

  // Domanda 11
  var q11 = form.addMultipleChoiceItem();
  q11.setTitle('11. In un contesto aziendale o scolastico/amministrativo, quando è più opportuno o necessario adottare una FEQ (o firma digitale qualificata) rispetto a una FEA?')
    .setPoints(1)
    .setRequired(true)
    .setChoices([
      q11.createChoice('Quando si richiedono garanzie massime di identità certificata da QTSP, dispositivo qualificato ed equivalenza legale alla firma autografa per atti e documenti rilevanti', true),
      q11.createChoice('Quando non si vuole tracciare chi ha firmato il documento', false),
      q11.createChoice('Quando si vuole evitare qualsiasi controllo sull\'integrità del file', false),
      q11.createChoice('Solo per bozze provvisorie destinate a essere cancellate', false)
    ]);

  // Domanda 12 (Risposta aperta - valutazione manuale)
  var q12 = form.addParagraphTextItem();
  q12.setTitle('12. Confronta FEA e FEQ indicando almeno tre aspetti distintivi (es. requisiti normativi/tecnici, certificato qualificato e QTSP, dispositivo QSCD, efficacia probatoria ed esempi d\'uso) e spiega perché la FEQ offre maggiori garanzie di fiducia digitale.')
    .setHelpText(
      'Criteri di valutazione (max 3 punti): confronto chiaro su almeno tre criteri (requisiti ex art. 26 eIDAS vs requisiti aggiuntivi FEQ, ' +
      'ruolo del QTSP e del certificato qualificato, dispositivo QSCD, efficacia probatoria ex art. 25 eIDAS / art. 2702 c.c., esempi concreti) ' +
      'con spiegazione coerente del maggiore livello di affidabilità e valore probatorio della FEQ.'
    )
    .setPoints(3)
    .setRequired(true);

  Logger.log('Modulo creato con successo!');
  Logger.log('Link modifica (docente): ' + form.getEditUrl());
  Logger.log('Link compilazione (studenti): ' + form.getPublishedUrl());
}
```