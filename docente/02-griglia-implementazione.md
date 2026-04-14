# Griglia di Valutazione — Fase 2: Implementazione

**Peso sul voto finale**: 50%  
**Punteggio massimo di fase**: 10  
**Contributo al voto finale**: punteggio_fase × 0.5

Il punteggio di questa fase contribuisce al voto complessivo. Il cap per livello (7/9/10) si applica al **voto finale**, non al punteggio di ogni singola fase.

---

## Procedura di valutazione tecnica

Prima di compilare la griglia, eseguite questa procedura:

```bash
git clone <url-repository>
cd <repository>
cp .env.example .env          # impostate valori di test (es. password: test1234)
docker-compose up --build
```

Attendete l'avvio completo, leggete i log per errori fatali, poi aprite il browser.

---

## Criteri di valutazione

| Criterio | Peso nella fase |
|----------|:--------------:|
| C1 — Avvio corretto (`docker-compose up`) | 20% |
| C2 — Funzionalità implementate | 25% |
| C3 — Correttezza architetturale | 20% |
| C4 — Qualità Docker e infrastruttura | 15% |
| C5 — Documentazione e diario | 10% |
| C6 — Integrazione NoSQL e secondo backend *(Livello 1+ obbligatorio)* | 10% |

> **Nota Livello 0**: il criterio C6 non si applica. I pesi degli altri criteri vengono riscalati proporzionalmente: C1 22%, C2 28%, C3 22%, C4 17%, C5 11%.

**Formula Livello 0**: `(C1×2.2 + C2×2.8 + C3×2.2 + C4×1.7 + C5×1.1) / 10`  
**Formula Livello 1+**: `(C1×2 + C2×2.5 + C3×2 + C4×1.5 + C5×1 + C6×1) / 10`

---

## Descrittori per punteggio

### C1 — Avvio corretto (`docker-compose up`)

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | `docker-compose up --build` parte senza errori fatali. Tutti i servizi sono in stato `Up` dopo l'avvio. Il frontend è raggiungibile nel browser. Il backend risponde (Swagger UI o endpoint base). |
| **7–8** | L'avvio funziona con un piccolo intervento manuale (es. ordine delle dipendenze, healthcheck mancante). Dopo l'intervento tutto funziona. |
| **6** | L'avvio ha qualche problema ma almeno 2 servizi su 4 funzionano. Il frontend o il backend è raggiungibile. |
| **4–5** | L'avvio fallisce ma il codice è presente e strutturato. Il problema è identificabile (es. porta già in uso, variabile d'ambiente mancante). |
| **1–3** | `docker-compose up` produce errori che impediscono di avviare qualsiasi servizio. Oppure il `docker-compose.yml` è assente. |

---

### C2 — Funzionalità implementate

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Tutte (o quasi) le funzionalità pianificate nel documento di progetto sono implementate e funzionanti. Gli endpoint coprono le operazioni CRUD richieste. Il frontend consuma le API in modo corretto. I casi limite (es. elemento non trovato → 404, validazione input) sono gestiti. |
| **7–8** | La maggior parte delle funzionalità pianificate è implementata. Mancano funzionalità secondarie o qualche gestione di errore. Il flusso principale (es. creazione e lettura di un'entità) funziona correttamente. |
| **6** | Le funzionalità di base (es. almeno un CRUD completo) sono presenti. Mancano alcune funzionalità pianificate o c'è un'integrazione parziale frontend-backend. |
| **4–5** | Solo alcune funzionalità isolate funzionano. L'integrazione frontend-backend è parziale o mancante. |
| **1–3** | Quasi nessuna funzionalità funzionante. Il backend restituisce dati hardcoded o il frontend usa solo mock. |

---

### C3 — Correttezza architetturale

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | L'architettura rispetta il progetto: ogni servizio ha il ruolo corretto, il frontend non accede direttamente al DB, Nginx fa il routing corretto. La separazione dei layer è rispettata (routing, business logic, accesso dati). |
| **7–8** | L'architettura è sostanzialmente corretta con qualche deviazione minore (es. logica di accesso al DB direttamente nel router invece che in un service layer). |
| **6** | L'architettura di base è rispettata ma ci sono deviazioni significative (es. il frontend chiama direttamente un servizio senza passare da Nginx, o il backend ha tutta la logica nel file main). |
| **4–5** | L'architettura è parzialmente rispettata. Uno o più servizi hanno ruoli non corretti o confusi. |
| **1–3** | L'architettura non è rispettata. Es. nessun API gateway, il frontend fa chiamate dirette al DB, i servizi non sono separati. |

---

### C4 — Qualità Docker e infrastruttura

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | `docker-compose.yml` ben strutturato con tutti i servizi, networks e volumi appropriati. Dockerfile puliti (multi-stage o minimali). File `.env.example` presente con tutte le variabili. `.gitignore` corretto (niente `.env`, `node_modules`, `__pycache__`, build artifacts). Nessuna credenziale hardcoded nel codice o nei file versionati. |
| **7–8** | Docker ben configurato con piccole imprecisioni (es. volume mancante per il DB, healthcheck assente). Nessuna credenziale hardcoded. |
| **6** | Docker funzionante ma con configurazione approssimativa (es. immagini base troppo pesanti, dipendenze non pin-ate, `.env.example` mancante). |
| **4–5** | Docker funzionante ma con problemi chiari: credenziali hardcoded, `.env` committato, nessun volume per il DB. |
| **1–3** | Docker mal configurato, credenziali nel codice sorgente, struttura del repository disorganizzata. |

---

### C5 — Documentazione e diario

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | README chiaro con istruzioni di avvio, prerequisiti e descrizione del progetto. Diario di lavoro presente in `docs/diary.md`, aggiornato e con sessioni di entrambi gli studenti. I prompt principali sono tracciati. |
| **7–8** | README presente con istruzioni essenziali. Diario presente e aggiornato, anche se non per ogni sessione. |
| **6** | README presente ma incompleto. Diario presente ma compilato in modo sommario o solo da uno studente. |
| **4–5** | README molto scarno (solo nome del progetto). Diario assente o compilato solo alla fine. |
| **1–3** | README assente. Diario assente. |

---

### C6 — Integrazione NoSQL e secondo backend *(Livello 1+ obbligatorio)*

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Il secondo backend è funzionante e dedicato a un sotto-dominio distinto. Il DB NoSQL viene effettivamente usato (dati scritti e letti). Il frontend consuma le API di entrambi i backend. Il routing Nginx è corretto per entrambi. I due backend non comunicano direttamente tra loro. |
| **7–8** | Il secondo backend funziona e il NoSQL è integrato, ma con qualche limitazione (es. il frontend consuma le API di un solo backend, o il NoSQL ha solo operazioni di lettura). |
| **6** | Secondo backend presente ma con endpoint molto limitati. Il NoSQL è configurato come servizio Docker ma usato marginalmente. |
| **4–5** | Secondo backend presente ma non funzionante o non integrato con il NoSQL. |
| **1–3** | Secondo backend assente o NoSQL non integrato (solo presenza del container senza utilizzo). |

---

### Criteri aggiuntivi — Livello 2 (feature avanzata)

Per le coppie che hanno implementato una feature del Livello 2, valutate la feature come **bonus** che può alzare il punteggio di C2 e C3 fino al massimo (non oltre 10).

| Feature | Cosa valutare |
|---------|--------------|
| **JWT** | Il login funziona, il token viene validato, le rotte protette restituiscono 401 senza token, i ruoli sono differenziati |
| **Message Queue** | I messaggi vengono pubblicati e consumati correttamente, il flusso è visibile (es. log o dato nel DB) |
| **WebSocket** | La connessione WebSocket si stabilisce, i dati arrivano al frontend in real-time senza refresh |
| **CI/CD GitHub Actions** | Il workflow esiste, esegue linting/test/build, il badge nel README mostra lo stato |

---

## Tabella di calcolo rapido

| Coppia | Livello | C1 `/10` | C2 `/10` | C3 `/10` | C4 `/10` | C5 `/10` | C6 `/10` | **Punteggio fase** |
|--------|:-------:|:--------:|:--------:|:--------:|:--------:|:--------:|:--------:|:-----------------:|
| | | | | | | | | |
| | | | | | | | | |

**Contributo al voto finale**: `punteggio_fase × 0.5`
