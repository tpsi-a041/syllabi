# Griglia di Valutazione — Fase 3: Presentazione orale

**Peso sul voto finale**: 30%  
**Punteggio massimo di fase**: 10  
**Contributo al voto finale**: punteggio_fase × 0.3

> **Nota**: il punteggio di questa fase è in linea di principio **individuale** — se emerge una differenza evidente di contributo tra i due studenti, potete differenziare i punteggi. Se i contributi sono equivalenti, assegnate lo stesso punteggio a entrambi.

---

## Struttura del colloquio

| Momento | Durata | Responsabilità |
|---------|:------:|---------------|
| Demo live del progetto | 15 min | Gli studenti mostrano il progetto in esecuzione |
| Q&A del docente | 10 min | Il docente fa domande ad entrambi gli studenti |

---

## Criteri di valutazione

| Criterio | Peso nella fase |
|----------|:--------------:|
| C1 — Qualità della demo | 20% |
| C2 — Comprensione dei flussi di dati | 35% |
| C3 — Padronanza delle tecnologie | 30% |
| C4 — Risposta al Q&A incrociato | 15% |

**Formula**: `(C1×2 + C2×3.5 + C3×3 + C4×1.5) / 10`

---

## Descrittori per punteggio

### C1 — Qualità della demo

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | La demo è fluida e strutturata. Gli studenti mostrano almeno un flusso end-to-end completo (azione utente → frontend → backend → DB → risposta visibile). Mostrano e commentano il `docker-compose.yml`. Le funzionalità principali sono dimostrate in modo chiaro. |
| **7–8** | La demo è chiara e mostra le funzionalità principali. Qualche incertezza nella presentazione ma il flusso end-to-end è dimostrato. |
| **6** | La demo mostra alcune funzionalità ma non un flusso end-to-end completo. La presentazione è disorganizzata ma il progetto funziona. |
| **4–5** | La demo è parziale: il progetto funziona solo in parte o gli studenti faticano a mostrare cosa fa. |
| **1–3** | Il progetto non funziona durante la demo oppure gli studenti non riescono a dimostrarne il funzionamento. |

---

### C2 — Comprensione dei flussi di dati

Valutate la capacità di tracciare il percorso di una richiesta HTTP dall'utente al database e ritorno.

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Lo studente sa descrivere con precisione il percorso completo di una richiesta: browser → Nginx (con routing) → backend (endpoint, validazione, logica) → DB (query, risultato) → risposta al browser. Sa spiegare cosa succederebbe se uno dei passaggi fallisse. |
| **7–8** | Sa descrivere il flusso correttamente per la parte principale. Qualche incertezza sui dettagli (es. cosa fa esattamente Nginx internamente) ma la comprensione generale è corretta. |
| **6** | Conosce i passaggi principali del flusso ma non sa spiegare i meccanismi (es. sa che "Nginx manda la richiesta al backend" ma non sa perché o come). |
| **4–5** | Comprensione parziale del flusso: sa che ci sono più componenti ma non sa spiegare come comunicano. |
| **1–3** | Non sa spiegare il flusso di una richiesta. Non sa dove va la richiesta dopo Nginx o come il backend accede al DB. |

---

### C3 — Padronanza delle tecnologie

Valutate la comprensione delle scelte tecniche principali del progetto.

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Sa spiegare il ruolo di ogni tecnologia e le ragioni delle scelte fatte. Sa confrontare le tecnologie tra loro (es. perché MongoDB invece di PostgreSQL per quel sotto-dominio). Sa spiegare l'architettura Docker (networks, volumi, Dockerfile). Per Livello 2: sa spiegare come funziona la feature avanzata implementata. |
| **7–8** | Sa spiegare il ruolo di ogni tecnologia ma con qualche lacuna sulle motivazioni delle scelte. Conosce l'architettura Docker nei suoi aspetti principali. |
| **6** | Sa il nome delle tecnologie e a cosa servono in modo generale ("PostgreSQL è il database") ma fatica a spiegare le scelte specifiche del proprio progetto. |
| **4–5** | Conoscenza superficiale: sa nominare le tecnologie ma non sa spiegare il loro ruolo nell'architettura o perché sono state scelte. |
| **1–3** | Non sa spiegare le tecnologie usate nel proprio progetto. |

---

### C4 — Risposta al Q&A incrociato

Valutate la capacità di rispondere a domande su parti del progetto sviluppate principalmente dall'altro studente della coppia.

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Sa rispondere a domande su qualsiasi parte del progetto, incluse quelle sviluppate principalmente dall'altro. Dimostra una comprensione completa dell'intero sistema, non solo della propria parte. |
| **7–8** | Sa rispondere alla maggior parte delle domande incrociate. Qualche incertezza su dettagli specifici della parte dell'altro, ma la comprensione generale è presente. |
| **6** | Sa rispondere a domande sulla propria parte ma è in difficoltà sulle domande incrociate. Conosce a grandi linee cosa fa la parte dell'altro. |
| **4–5** | Sa rispondere solo su ciò che ha sviluppato di persona. Non sa descrivere la parte dell'altro. |
| **1–3** | Non sa rispondere nemmeno a domande sulla propria parte o dimostra di non aver compreso il progetto nel suo insieme. |

---

## Domande guida per il Q&A

Usate queste domande come punto di partenza. Adattatele al progetto specifico della coppia.

**Flussi di dati**:
- "Mostrami cosa succede, passo per passo, quando un utente clicca su [pulsante principale del loro progetto]"
- "Come fa Nginx a sapere che `/api/` deve andare al backend e non al frontend?"
- "Cosa succede nel backend quando riceve questa richiesta? Dove va a prendere i dati?"
- "Se il database non fosse raggiungibile, cosa riceverebbe il frontend?"

**Architettura Docker**:
- "Perché avete messo questi due servizi sullo stesso network Docker?"
- "Cosa succederebbe se toglieste il volume del database e riavviaste i container?"
- "Perché il database non è esposto sulla porta dell'host?"
- "Cosa fa questa riga del Dockerfile?"

**Database e modello dati**:
- "Perché avete strutturato le tabelle in questo modo? Potevate unirle?"
- "Se un utente cancella il suo account, cosa succede ai dati collegati?"
- (Livello 1+) "Perché avete scelto MongoDB/Redis per questa parte e non PostgreSQL?"

**Feature avanzata (Livello 2)**:
- (JWT) "Cosa contiene il token JWT? Dove viene verificata la firma?"
- (JWT) "Cosa succede se qualcuno modifica il payload del token?"
- (WebSocket) "Quando si apre la connessione WebSocket? Quando si chiude?"
- (Queue) "Cosa succede se backend-b è offline quando backend-a pubblica un messaggio?"

---

## Tabella di calcolo rapido

| Studente | Livello | C1 `/10` | C2 `/10` | C3 `/10` | C4 `/10` | **Punteggio fase** |
|---------|:-------:|:--------:|:--------:|:--------:|:--------:|:-----------------:|
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

**Contributo al voto finale**: `punteggio_fase × 0.3`
