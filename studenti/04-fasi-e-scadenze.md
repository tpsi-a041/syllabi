# Fasi e Scadenze

Il progetto dura **4 settimane** (circa 20 giorni lavorativi). È strutturato in tre fasi valutate più un checkpoint intermedio e una peer review.

---

## Calendario

| Giorno | Attività |
|:------:|---------|
| **1** | Presentazione del progetto, formazione coppie |
| **2** | ⚑ Scelta tema e livello — comunicazione al docente con motivazione |
| **3** | Eventuale approvazione tema personalizzato |
| **4 – 7** | Fase 1: progettazione |
| **7** | ⚑ **CONSEGNA Fase 1** — documento di progetto |
| **8 – 13** | Fase 2: setup Docker, struttura del progetto, primi endpoint |
| **14** | ◆ **Checkpoint intermedio** (obbligatorio, non valutato) |
| **15 – 25** | Fase 2: completamento funzionalità, integrazione, test |
| **25** | ⚑ **CONSEGNA Fase 2** — repository GitHub funzionante |
| **26 – 27** | Peer review con altra coppia, preparazione presentazione |
| **28 – 30** | ⚑ **Fase 3** — Presentazioni orali (calendario stabilito dal docente) |

---

## Fase 1 — Progettazione

**Giorni**: 4 – 7  
**Peso sul voto finale**: 20%

### Come consegnare

Formato accettato (usate quello che preferite):
- File `docs/design.md` nel repository GitHub, oppure
- File `docs/design.pdf` caricato nel repository, oppure
- Issue GitHub dedicata con allegati

### Contenuto obbligatorio

#### 1. Diagramma architetturale
- Elenca tutti i servizi Docker con il loro nome e tecnologia
- Mostra le relazioni tra i servizi (chi chiama chi, su quale network)
- Indica le porte esposte all'esterno
- Strumenti accettati: disegno a mano (foto), ASCII art, [Excalidraw](https://excalidraw.com), [draw.io](https://draw.io)

#### 2. Schema ER — database relazionale
- Tutte le tabelle con i loro attributi e tipi di dato
- Chiavi primarie (PK) e chiavi esterne (FK)
- Cardinalità delle relazioni (1:N, M:N)

#### 3. Schema NoSQL *(solo Livello 1+)*
- Struttura dei documenti MongoDB oppure chiavi/strutture Redis
- Motivazione: perché quella parte del dominio usa NoSQL invece di PostgreSQL?

#### 4. Specifica API

Tabella con:

| Metodo | URL | Descrizione | Body (se POST/PUT) | Risposta attesa |
|--------|-----|-------------|---------------------|-----------------|
| GET | /api/items | Lista tutti gli item | — | `[{id, name, ...}]` |
| POST | /api/items | Crea un item | `{name, description}` | `{id, name, ...}` |
| ... | ... | ... | ... | ... |

Elencate **tutti** gli endpoint che pianificate di implementare.

#### 5. Wireframe / mockup frontend
- Schizzo delle schermate principali (anche carta + penna va bene)
- Indicate quale componente Angular corrisponde a ogni schermata
- Non è richiesto un mockup ad alta fedeltà grafica

#### 6. Motivazione tecnica
- Perché avete scelto quel tema?
- Perché avete scelto quel livello?
- (Livello 1+) Perché MongoDB o Redis per quel sotto-dominio specifico?

#### 7. Struttura e navigabilità del documento
- Il documento deve essere ordinato in sezioni chiare e facilmente consultabili
- Usate titoli coerenti e, se utile, un indice iniziale con link interni
- Chi legge deve trovare rapidamente diagramma, schema ER/NoSQL, API e wireframe

---

## Fase 2 — Implementazione

**Giorni**: 8 – 25  
**Peso sul voto finale**: 50%

### Come consegnare

- Repository GitHub **pubblico**, oppure privato con il docente aggiunto come collaboratore
- Il README del repository deve spiegare come avviare il progetto (comandi, variabili d'ambiente)
- Inviate l'URL del repository al docente entro la fine del Giorno 25

### Checklist pre-consegna

- [ ] `docker-compose up --build` avvia tutti i servizi senza errori fatali
- [ ] Il frontend è raggiungibile nel browser
- [ ] Gli endpoint principali del backend rispondono (verificabile dal browser o da `/docs`)
- [ ] Le funzionalità principali includono gestione dei casi limite (es. risorsa non trovata → `404`, input non valido → `400`/`422`)
- [ ] La separazione dei layer è rispettata (routing, business logic, accesso dati)
- [ ] Il README contiene i comandi per avviare il progetto
- [ ] File `.env.example` con tutti i nomi delle variabili d'ambiente (senza valori reali)
- [ ] File `.gitignore` appropriato: niente `.env`, niente `node_modules/`, niente `__pycache__/`, niente build artifacts
- [ ] `docker-compose.yml` include reti e volumi coerenti con i servizi (in particolare persistenza DB)
- [ ] Dockerfile e configurazione Docker sono puliti e minimali (niente credenziali hardcoded, dipendenze coerenti)
- [ ] Il diario di lavoro è presente e aggiornato in `docs/diary.md`

### Checkpoint intermedio (Giorno 14)

Durata: ~10 minuti per coppia. **Non valutato, ma obbligatorio**.

Il docente vuole vedere:
- Lo stato attuale del repository
- Cosa funziona e cosa no
- Eventuali blocchi tecnici o domande architetturali

Non serve avere tutto funzionante. Serve capire dove siete e pianificare i giorni rimanenti.

---

## Fase 3 — Presentazione orale

**Giorni**: 28 – 30  
**Peso sul voto finale**: 30%  
**Slot per coppia**: 15 minuti di demo + 10 minuti di domande

### Struttura della presentazione

**Demo (15 minuti)**:

1. Avviate il progetto con `docker-compose up` (o dimostrate che è già in esecuzione)
2. Mostrate le funzionalità principali navigando il frontend
3. Mostrate almeno **un flusso end-to-end completo**: l'utente fa un'azione → il frontend chiama un'API → il backend interroga il DB → la risposta viene visualizzata
4. Aprite `docker-compose.yml` e spiegate i servizi

**Q&A (10 minuti)**:

- Il docente fa domande su flussi di dati, scelte architetturali e tecnologie
- **Le domande possono essere rivolte a uno studente su parti sviluppate principalmente dall'altro**
- Non è necessario ricordare ogni riga di codice: dovete saper spiegare il *perché* delle scelte

### Come prepararsi al Q&A

Ripassate a memoria questi flussi e concetti:

- Il percorso completo di una richiesta HTTP: browser → Nginx → backend → DB → risposta → browser
- Cosa succede se un passaggio fallisce (es. DB non raggiungibile, token non valido, endpoint inesistente)
- La struttura del `docker-compose.yml`: cosa fa ogni servizio, come comunicano tra di loro
- Lo schema ER: le tabelle, le relazioni, perché sono strutturate così
- Come Nginx fa il routing (quale `location` manda la richiesta dove)
- (Livello 1+) Perché avete scelto MongoDB o Redis per quel sotto-dominio
- (Livello 2) Come funziona la feature avanzata che avete implementato

---

## Peer Review (Giorni 26 – 27)

Prima della presentazione, ogni coppia **scambia il proprio repository con un'altra coppia** e compila una breve scheda di feedback:

1. `docker-compose up --build` funziona? (sì / no — se no, quale errore)
2. Il README è chiaro? Si capisce come avviare il progetto?
3. Le funzionalità principali funzionano? (lista breve)
4. Cosa potreste migliorare? (2–3 suggerimenti concreti)

La scheda viene consegnata al docente e condivisa con la coppia valutata. **Non influenza il voto**, ma può aiutarvi a trovare bug last-minute.
