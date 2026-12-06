# Fogli di lavoro per l'agente di SolidCraft – oggetti pieni e vuoti

*Guida per docenti di meccanica ed elettronica · 6 dicembre 2026*

> **Scopo.** Un metodo per scrivere in pochi minuti un **foglio di lavoro** che l'agente di SolidCraft esegue correttamente al primo colpo, e per **controllare** che l'abbia fatto. Vale per i pezzi pieni (piastre, flange, staffe, distanziali) e per quelli vuoti (scatole, gusci, contenitori).
>
> **Documenti collegati:** [Lessico tecnico per contenitori elettronici](lessico-tecnico-contenitori.md) (le parole giuste) · [Esercitazioni sui fogli di lavorazione](esercitazioni-fogli-di-lavorazione.md) (il metodo in sette passi) · [Dispensa del contenitore LoRaWAN, sezione 9](dispensa-contenitore-lorawan.md#9-configurazione-dellassistente-acp) (come collegare l'agente) · [Progettare con l'AI](progettare-con-ai.md) (il percorso completo)

## Indice

1. [Come lavora l'agente: cinque cose da sapere](#1-come-lavora-lagente-cinque-cose-da-sapere)
2. [Il foglio in sei parti](#2-il-foglio-in-sei-parti)
3. [L'intestazione fissa da incollare una volta](#3-lintestazione-fissa-da-incollare-una-volta)
4. [L'ordine delle lavorazioni: pieni e vuoti](#4-lordine-delle-lavorazioni-pieni-e-vuoti)
5. [Frasi pronte](#5-frasi-pronte)
6. [Esempio 1 – Pieno: piastra con quattro fori lamati](#6-esempio-1--pieno-piastra-con-quattro-fori-lamati)
7. [Esempio 2 – Pieno: flangia con mozzo](#7-esempio-2--pieno-flangia-con-mozzo)
8. [Esempio 3 – Vuoto: scatola per una scheda](#8-esempio-3--vuoto-scatola-per-una-scheda)
9. [Controllare il lavoro dell'agente](#9-controllare-il-lavoro-dellagente)
10. [Come fare in fretta](#10-come-fare-in-fretta)
11. [Esercizi](#11-esercizi)

---

## 1. Come lavora l'agente: cinque cose da sapere

Le regole del foglio vengono da come l'agente lavora davvero. SolidCraft gli fornisce una guida ufficiale di modellazione (la *skill* `solidcraft-modeling`), e queste sono le cinque idee che contano per chi scrive il foglio.

| # | Come lavora l'agente | Cosa significa per il foglio |
|---|---|---|
| 1 | **Prima i numeri, poi il modello.** Calcola parametri, posizioni, volume e ingombro attesi prima di costruire. | Dare **parametri con un nome** e un **riferimento chiaro**. Chiedere il volume atteso. |
| 2 | **Costruisce a gruppi di comandi** (3–4 per un pezzo). Un gruppo è "tutto o niente": se un passo fallisce, l'intero gruppo viene annullato. | Dividere il foglio in **blocchi**, con una pausa dopo ciascuno. |
| 3 | **"Fatto" non vuol dire giusto.** Un taglio che manca il pezzo risponde comunque "ok". Conta solo una **misura** (volume, ingombro) che coincide con il valore calcolato. | Scrivere i **valori attesi** e chiedere il confronto dopo ogni blocco. |
| 4 | **Ogni messaggio è un solo passo di Annulla.** Tutto quello che l'agente fa in risposta a un messaggio si annulla con un unico Ctrl+Z. | Un blocco per messaggio: se un blocco va male, un Ctrl+Z e si riscrive solo quello. |
| 5 | **Raccorda prima di svuotare.** Gli spigoli esterni si arrotondano prima dello svuotamento, così l'interno segue i raccordi; il bordo dell'apertura invece dopo. | Rispettare l'**ordine standard** delle lavorazioni (sezione 4). |

Altre due cose utili:
- l'agente **vede la selezione**: se si seleziona una faccia o uno spigolo e si scrive "questa faccia", sa di cosa si parla. Lo stesso fanno **Allega selezione** e **Allega vista** nel pannello;
- con le autorizzazioni su **Ask**, ogni comando chiede conferma: è il modo giusto per le prime prove. Con **Edits** l'agente modifica il modello senza chiedere.

---

## 2. Il foglio in sei parti

| Parte | Cosa contiene | Esempio |
|---|---|---|
| **A. Intestazione fissa** | Le regole di lavoro, uguali per tutti i pezzi. Si incolla **una volta** all'inizio della conversazione. | Sezione 3 |
| **B. Pezzo** | Nome, a cosa serve, materiale e processo, numero di corpi. | "Piastra di fissaggio, PLA, stampa FDM, un corpo: Piastra" |
| **C. Parametri** | Ogni misura importante con un **nome**, un valore e una breve spiegazione. | `L = 80 mm  lunghezza` |
| **D. Riferimento** | Dove sta l'origine e come sono orientati gli assi. | "Pezzo centrato sull'origine, appoggiato sul piano XY, Z verso l'alto" |
| **E. Lavorazioni** | Le operazioni **in ordine**, divise in blocchi, ognuna con un nome. Le quote si danno **in parallelo**, cioè tutte dall'origine o dai parametri. | "BLOCCO 1 – Forma base: …" |
| **F. Valori attesi e stampa** | Volume e ingombro dopo ogni blocco (o la richiesta di calcolarli), faccia di stampa, formato di esportazione. | "Ingombro 80 × 50 × 6; volume finale circa 23 335 mm³" |

**Perché i parametri con un nome.** Una quota scritta come espressione (`L/2 - inset`) segue il parametro quando questo cambia; un numero fisso no. Così lo stesso foglio genera pezzi di misure diverse cambiando un valore, invece di riscrivere tutto.

**Perché l'origine al centro.** Con il pezzo centrato, specchi e serie lavorano dai piani principali e le quote diventano simmetriche (`±L/2`). Per le scatole conviene l'origine al centro del fondo, sul piano d'appoggio.

**Perché le quote in parallelo.** Se ogni quota parte dalla precedente (quote in serie), un errore si propaga a tutte le successive. Se tutte partono dall'origine, un errore resta isolato.

---

## 3. L'intestazione fissa da incollare una volta

Si incolla all'inizio di ogni nuova conversazione con l'agente. Poi basta inviare le parti B–F di ciascun pezzo.

```text
Sei l'assistente di modellazione di SolidCraft. Regole per tutta la conversazione:
1. Unità: millimetri. Crea come parametri tutte le misure che ti do con un nome
   e usa espressioni dei parametri per posizioni e quote.
2. Prima di costruire scrivi un piano breve: parametri, posizione del pezzo,
   lavorazioni in ordine, volume e ingombro attesi calcolati da te.
   Per i pezzi semplici procedi subito; per gli altri aspetta il mio OK.
3. Lavora un blocco alla volta. Dopo ogni blocco misura volume e ingombro,
   confrontali con i valori attesi e scrivimi la tabella atteso / misurato.
   Se non coincidono, fermati e spiegami perché.
4. Dai a ogni lavorazione e a ogni corpo il nome scritto nella scheda.
5. Raccorda gli spigoli esterni prima dello svuotamento, tranne il bordo
   dell'apertura, che va raccordato dopo.
6. Non cancellare, non aprire e non sostituire progetti senza chiedermelo.
7. Alla fine fai uno screenshot isometrico e, se ci sono elementi interni,
   uno dall'alto.
```

---

## 4. L'ordine delle lavorazioni: pieni e vuoti

L'ordine segue la regola **dal generale al particolare**: prima la forma, poi ciò che la modifica, infine i dettagli. Un dettaglio fatto troppo presto si rompe quando cambia una misura principale.

| Blocco | Pezzo pieno | Pezzo vuoto |
|---|---|---|
| 1 – Forma base | Parametri, schizzo del contorno, estrusione (o rivoluzione) | Parametri, blocco esterno pieno |
| 2 – Forma esterna | Raccordi e smussi degli spigoli esterni principali | Raccordi degli spigoli esterni, **poi svuotamento** (shell) con lo spessore di parete |
| 3 – Aggiunte | Nervature, mozzi, colonnine | Colonnine, nervature interne, paratie, labbro del coperchio |
| 4 – Tagli e fori | Fori, lamature, asole, tasche; serie e specchi | Aperture nelle pareti, fori delle colonnine, feritoie; serie e specchi |
| 5 – Dettagli e stampa | Smussi piccoli, scritte; faccia di stampa, esportazione | Raccordo del bordo, scritte; faccia di stampa, esportazione |

Due regole da ricordare:
- **prima le aggiunte, poi i tagli.** Un'aggiunta fatta dopo un taglio può richiuderlo;
- **una serie (o uno specchio) si fa sull'elemento originale**, non su un'altra serie.

---

## 5. Frasi pronte

| Per ottenere… | Scrivere… | Lavorazione in SolidCraft |
|---|---|---|
| un blocco con un contorno | "Schizzo sul piano XY: rettangolo centrato L × W. Estrudi di T verso +Z." | schizzo + estrusione |
| un pezzo tondo | "Cilindro di diametro D e altezza T, centrato sull'origine, asse Z." | cilindro |
| un guscio aperto | "Svuota il corpo togliendo la faccia superiore, spessore wall." | svuotamento (shell) |
| uno spigolo arrotondato | "Raccorda R gli spigoli verticali esterni." | raccordo (fillet) |
| uno spigolo smussato | "Smussa 1 × 45° lo spigolo superiore esterno del mozzo." | smusso (chamfer) |
| un foro per vite | "Foro passante per vite M3 (diametro 3,4) in X = …, Y = … dalla faccia superiore." | foro |
| un foro con la testa incassata | "Foro lamato per M3: diametro 3,4 passante, lamatura Ø 6,5 profonda 3,3." | foro lamato (counterbore) |
| fori uguali in griglia | "Ripeti il foro in serie rettangolare: 2 in X con passo L − 2·inset, 2 in Y con passo W − 2·inset." | serie rettangolare |
| fori su una circonferenza | "Ripeti il foro in serie circolare attorno all'asse Z, n copie." | serie circolare |
| una copia simmetrica | "Specchia la colonnina rispetto al piano YZ." | specchio |
| un'apertura in una parete | "Sulla parete frontale (−Y): apertura rettangolare 12 × 7, centrata in X = 0, da Z = 8 a Z = 15, passante." | schizzo sulla parete + taglio |
| una colonnina per vite | "Colonnina Ø 7 alta 6 sul fondo interno in (X, Y), con foro Ø 2,5 per vite autofilettante M3." | estrusione di un anello |
| preparare la stampa | "Segna come faccia di stampa il fondo esterno ed esporta in 3MF appoggiato su quella faccia." | faccia di stampa + esportazione |

Per altre parole (nomi delle parti, posizioni relative, tipi di quota) vedi il [Lessico tecnico](lessico-tecnico-contenitori.md).

---

## 6. Esempio 1 – Pieno: piastra con quattro fori lamati

È lo stesso pezzo che SolidCraft usa come esempio nella propria guida per gli agenti, e il suo volume è verificato dai test automatici del progetto: è un buon primo collaudo dell'agente.

```text
PEZZO: Piastra di fissaggio. PLA, stampa FDM. Un corpo: "Piastra".

PARAMETRI
L = 80 mm      lunghezza
W = 50 mm      larghezza
T = 6 mm       spessore
inset = 8 mm   distanza dei fori dai bordi
R = 5 mm       raggio dei raccordi agli angoli

RIFERIMENTO: piastra centrata sull'origine, appoggiata sul piano XY,
spessore verso +Z.

BLOCCO 1 – Forma base
1. "Contorno": schizzo sul piano XY, rettangolo centrato L × W.
2. "Piastra": estrusione di T verso +Z.
3. "Angoli": raccordo R sui 4 spigoli verticali.
Atteso: ingombro 80 × 50 × 6; volume 23 871,2 mm³.
Fermati.

BLOCCO 2 – Fori
4. "Foro": foro lamato per vite M3 dalla faccia superiore, in
   X = L/2 − inset, Y = W/2 − inset. Diametro 3,4 passante,
   lamatura Ø 6,5 profonda 3,3.
5. "Fori": serie rettangolare di "Foro", 2 × 2, passo L − 2·inset in X
   e W − 2·inset in Y.
Atteso: volume 23 335,2 mm³ (ogni foro toglie 134,0 mm³).
Fermati.

PROVA PARAMETRICA: porta L a 120 mm. Atteso: volume 35 335,2 mm³,
i fori restano negli angoli. Poi riporta L a 80 mm.

STAMPA: faccia di stampa = faccia inferiore. Esporta "piastra.3mf".
```

---

## 7. Esempio 2 – Pieno: flangia con mozzo

Introduce i pezzi tondi e la serie circolare.

```text
PEZZO: Flangia con mozzo. PLA, stampa FDM. Un corpo: "Flangia".

PARAMETRI
D = 60 mm      diametro del disco
T = 8 mm       spessore del disco
Dm = 30 mm     diametro del mozzo
Hm = 12 mm     altezza del mozzo sopra il disco
d = 16 mm      foro centrale
bcd = 45 mm    diametro della circonferenza dei fori
dh = 6,6 mm    fori di fissaggio (passanti M6)
n = 4          numero dei fori

RIFERIMENTO: asse della flangia = asse Z, disco appoggiato sul piano XY.

BLOCCO 1 – Forma base
1. "Disco": cilindro Ø D, altezza T, base sull'origine.
2. "Mozzo": cilindro Ø Dm, altezza Hm, base a Z = T, unito al disco.
Atteso: ingombro 60 × 60 × 20; volume 31 101,8 mm³.
Fermati.

BLOCCO 2 – Fori
3. "Foro centrale": foro Ø d passante lungo Z, dalla faccia superiore del mozzo.
4. "Foro fissaggio": foro Ø dh passante nel disco, in X = bcd/2, Y = 0.
5. "Fori fissaggio": serie circolare di "Foro fissaggio" attorno a Z, n copie.
Atteso: volume 25 985,7 mm³.
Fermati.

BLOCCO 3 – Dettagli
6. "Smusso mozzo": smusso 1 × 45° sullo spigolo superiore esterno del mozzo.
Atteso: volume 25 939,7 mm³.

STAMPA: faccia di stampa = fondo del disco. Esporta "flangia.3mf".
```

---

## 8. Esempio 3 – Vuoto: scatola per una scheda

Introduce lo svuotamento, l'ordine raccordi → svuotamento, le colonnine e le aperture nelle pareti.

```text
PEZZO: Scatola per scheda, aperta in alto (il coperchio è un pezzo a parte).
PLA, stampa FDM. Un corpo: "Base".

PARAMETRI
L = 70 mm      lunghezza esterna (X)
W = 50 mm      larghezza esterna (Y)
H = 30 mm      altezza esterna (Z)
wall = 2 mm    spessore di pareti e fondo
R = 4 mm       raggio degli spigoli verticali esterni
px = 52 mm     interasse dei fori della scheda in X
py = 32 mm     interasse dei fori della scheda in Y
hs = 6 mm      altezza delle colonnine sopra il fondo interno

RIFERIMENTO: origine al centro del fondo esterno, fondo sul piano XY,
Z verso l'alto. Parete frontale = lato −Y.

BLOCCO 1 – Blocco esterno
1. "Blocco": rettangolo centrato L × W sul piano XY, estruso di H verso +Z.
2. "Angoli": raccordo R sui 4 spigoli verticali esterni.
Atteso: ingombro 70 × 50 × 30; volume 104 588,0 mm³.
Fermati.

BLOCCO 2 – Svuotamento
3. "Guscio": svuota togliendo la faccia superiore, spessore wall.
Atteso: volume 19 676,1 mm³; il fondo interno è a Z = wall.
Fermati.

BLOCCO 3 – Colonnine
4. "Colonnina": anello Ø esterno 7, Ø interno 2,5 (foro per vite
   autofilettante M3), dal fondo interno (Z = wall) alto hs,
   in X = px/2, Y = py/2.
5. "Colonnine": serie rettangolare di "Colonnina", 2 × 2, passo px in X
   e py in Y.
Atteso: volume 20 481,9 mm³.
Fermati.

BLOCCO 4 – Apertura USB
6. "USB": sulla parete frontale (−Y), apertura rettangolare 12 × 7,
   centrata in X = 0, da Z = 8 a Z = 15, passante nella parete.
Atteso: volume 20 313,9 mm³ (l'apertura toglie 168 mm³).
Controllo: screenshot dall'alto per vedere le colonnine.

STAMPA: faccia di stampa = fondo esterno. Esporta "scatola.3mf".
```

> **Per il coperchio** si scrive un secondo foglio con lo stesso riferimento: piastra L × W spessa wall, raccordi R, labbro interno con un gioco di 0,3 mm per lato e quattro fori passanti Ø 3,4 sopra le colonnine. È il primo esercizio della sezione 11.

*I volumi attesi degli esempi 2 e 3 sono calcolati a mano con le formule dei solidi; quelli dell'esempio 1 vengono dalla guida ufficiale di SolidCraft. Gli esempi non sono ancora stati eseguiti nell'agente: se una misura non coincide, controllare prima il foglio e poi il calcolo.*

---

## 9. Controllare il lavoro dell'agente

| Dopo… | Controllare… | Segnale d'allarme |
|---|---|---|
| ogni blocco | la tabella **atteso / misurato** di volume e ingombro | differenza oltre lo 0,1 % |
| un taglio o un foro | che il **volume sia diminuito** della quantità prevista | volume invariato: il taglio ha mancato il pezzo |
| un raccordo o uno smusso | che il volume sia cambiato poco e nel verso giusto | volume invariato: lo spigolo scelto era un altro |
| uno svuotamento | lo spessore di parete e di fondo | parete più sottile negli angoli: raccordo fatto dopo lo svuotamento |
| colonnine e nervature | uno **screenshot dall'alto** | elementi nascosti dalle pareti nella vista isometrica |
| una modifica di parametro | che fori e aperture **seguano** la nuova misura | un foro resta fermo: la sua posizione era un numero fisso |
| la stampa | faccia di stampa segnata per ogni corpo | pezzo esportato "in piedi" |

**Errori tipici nel foglio, e come evitarli**

| Errore | Cosa succede | Come scriverlo |
|---|---|---|
| Origine non dichiarata | L'agente sceglie un angolo, e tutte le quote cambiano significato | Riga **RIFERIMENTO** sempre presente |
| Quote in serie ("10 mm dal foro precedente") | Gli errori si sommano | Quote dall'origine o da espressioni dei parametri |
| Numeri al posto dei parametri | Il pezzo non si ridimensiona | Ogni misura usata più volte ha un nome |
| "Fai un foro sul lato" | L'agente sceglie lato, verso e profondità | Faccia di partenza, posizione, diametro, profondità o "passante" |
| Svuotamento prima dei raccordi | Pareti sottili negli angoli | Ordine della sezione 4 |
| Troppe lavorazioni in un blocco | Un errore annulla tutto il blocco | 3–6 lavorazioni per blocco; le operazioni rischiose in un blocco a parte |
| Lavorazioni senza nome | Non si ritrovano nella cronologia | Un nome per ogni lavorazione, come negli esempi |
| Nessun valore atteso | Ci si accorge degli errori solo alla stampa | Valori attesi, o "calcola tu il volume atteso prima di costruire" |

---

## 10. Come fare in fretta

- **Riusare il foglio.** Per un pezzo simile si cambiano solo i parametri. Per un pezzo già costruito basta un messaggio: "porta L a 120 mm e W a 60 mm, poi misura".
- **Lasciare i conti all'agente.** Se non si ha tempo di calcolare il volume, si scrive: "prima di costruire, calcola volume e ingombro attesi di ogni blocco e scrivili". Lo scrive l'agente; il docente controlla solo che misurato e atteso coincidano.
- **Partire da un esempio.** Gli esempi 1–3 coprono la maggior parte dei pezzi semplici: piastre, dischi, scatole. Si copia quello più vicino e si cambiano parametri e lavorazioni.
- **Saltare il piano per i pezzi semplici.** L'intestazione dice già all'agente di procedere subito; il piano serve solo per i pezzi nuovi o complessi.
- **Un blocco per messaggio.** Se un blocco va male: Ctrl+Z (annulla tutto il blocco), si corregge quella parte del foglio e la si rimanda.

---

## 11. Esercizi

1. **Coperchio della scatola (esempio 3).** Scrivi il foglio del coperchio: piastra, raccordi, labbro con gioco, quattro fori sopra le colonnine. Calcola il volume atteso.
2. **Distanziale esagonale.** Prisma esagonale, chiave 8 mm, alto 15 mm, foro passante M4 (Ø 4,5). Scrivi il foglio con due blocchi e i valori attesi.
3. **Staffa a L.** Due ali 40 × 30 × 4 mm a 90°, raccordo interno R3, due fori M5 per ala. Decidi tu origine e ordine delle lavorazioni e motivali.
4. **Trova gli errori.** Riscrivi questo foglio in modo che l'agente non debba indovinare nulla:
   ```text
   Fai una scatola 60x40x25 con pareti da 2. Arrotonda gli angoli.
   Metti 4 colonnine per le viti e un buco per il cavo sul lato.
   ```

---

**Fonti**

- SolidCraft – guida ufficiale di modellazione per gli agenti (skill `solidcraft-modeling`, con la sua `reference.md`): [github.com/tangency-labs/solidcraft, cartella skills](https://github.com/tangency-labs/solidcraft/tree/main/skills/solidcraft-modeling)
- SolidCraft – guide di modifica e di verifica (skill `solidcraft-editing` e `solidcraft-checking`): [cartella skills](https://github.com/tangency-labs/solidcraft/tree/main/skills)
- SolidCraft – pannello Assistente, autorizzazioni Ask / Edits / All, annulla per messaggio: [docs/agent-chat.md](https://github.com/tangency-labs/solidcraft/blob/main/docs/agent-chat.md)
