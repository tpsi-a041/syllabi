# Stack Tecnologico

Questa pagina descrive ogni tecnologia del progetto: cos'è, perché è presente nell'architettura, e come si collega alle altre.

---

## Visione d'insieme

```
          Browser (utente)
                │
                ▼
     ┌──────────────────────┐
     │   Nginx — Gateway    │  ← unico punto di ingresso, porta 80
     └──────────┬───────────┘
                │
     ┌──────────┴──────────┐
     │                     │
     ▼                     ▼
┌──────────┐        ┌──────────────┐
│ FastAPI  │        │   Angular    │
│ Backend  │        │   Frontend   │
└────┬─────┘        └──────────────┘
     │
     ▼
┌──────────┐
│PostgreSQL│
│    DB    │
└──────────┘
```

Ogni richiesta parte dal browser, passa per Nginx e viene instradata al servizio corretto. Tutti i servizi girano in container Docker separati, coordinati da Docker Compose.

---

## Angular — Frontend

**Cos'è**: framework TypeScript di Google per costruire Single Page Application (SPA).

**Perché è nel progetto**: il frontend è l'interfaccia con cui l'utente interagisce. Angular gestisce il routing lato client (navigazione tra pagine senza ricaricare il browser), le chiamate HTTP al backend tramite `HttpClient`, e la reattività dei dati nell'interfaccia.

**Concetti chiave da conoscere**:

| Concetto | Descrizione |
|----------|-------------|
| **Componente** | Ogni "pezzo" dell'interfaccia è un componente (navbar, form, lista, ecc.) |
| **Routing** | `app-routing.module.ts` definisce quale componente mostrare per ogni URL |
| **Service** | Classe Angular che fa le chiamate HTTP e condivide dati tra componenti |
| **HttpClient** | Modulo per fare chiamate REST (GET, POST, PUT, DELETE) verso il backend |
| **Observable (RxJS)** | Le risposta HTTP in Angular sono asincrone — si gestiscono con `.subscribe()` |

**Come si collega**: il frontend invia richieste a URL che iniziano con `/api/` → Nginx le redirige al backend. L'utente vede solo una porta (80) e non sa che esistono servizi separati.

---

## FastAPI — Backend

**Cos'è**: framework Python moderno per costruire API REST, basato sulla tipizzazione standard di Python e sullo standard OpenAPI.

**Perché è nel progetto**: il backend contiene la **business logic** — validazione dei dati, regole di business, accesso al database. Espone un'API REST in formato JSON, consumata dal frontend.

**Concetti chiave da conoscere**:

| Concetto | Descrizione |
|----------|-------------|
| **Router** | Raggruppamento di endpoint per dominio (es. tutti gli endpoint `/users/` nello stesso file) |
| **Schema Pydantic** | Modelli di dati che validano automaticamente la struttura di input e output |
| **SQLAlchemy (ORM)** | Mappa le classi Python alle tabelle del database — non si scrivono query SQL a mano |
| **Dependency Injection** | Meccanismo per iniettare la sessione DB o altri servizi dentro gli endpoint |
| **Alembic** | Tool per le migrazioni del database (come evolve lo schema nel tempo) |

**Come si collega**: riceve richieste da Nginx (instradate da `/api/*`), interroga PostgreSQL tramite SQLAlchemy, e restituisce risposte JSON.

**Documentazione automatica**: FastAPI genera automaticamente una UI interattiva per testare le API su `/docs` (Swagger UI).

---

## PostgreSQL — Database relazionale

**Cos'è**: sistema di gestione database relazionale open source, uno dei più diffusi al mondo.

**Perché è nel progetto**: i dati strutturati dell'applicazione (utenti, entità principali, relazioni) richiedono un database con garanzie ACID (Atomicità, Consistenza, Isolamento, Durabilità) e con relazioni definite esplicitamente.

**Concetti chiave da conoscere**:

| Concetto | Descrizione |
|----------|-------------|
| **Schema ER** | Come le tabelle si relazionano tra loro (chiavi primarie e chiavi esterne) |
| **Chiave esterna** | Collega una riga di una tabella a una riga di un'altra (es. `prestito.utente_id → utente.id`) |
| **Migrazione** | Script che aggiorna lo schema del DB in modo controllato (gestita con Alembic) |
| **Transazione** | Gruppo di operazioni che vanno a buon fine tutte insieme o non si applicano affatto |

**Come si collega**: solo il backend accede direttamente al database. Il frontend non ha mai accesso diretto al DB — ogni dato passa attraverso il backend.

---

## Nginx — API Gateway

**Cos'è**: web server e reverse proxy ad alte prestazioni.

**Perché è nel progetto**: è il **punto di ingresso unico** del sistema. Il browser vede un solo indirizzo (porta 80); non sa che esistono un frontend e un backend separati. Nginx decide dove instradare ogni richiesta in base all'URL.

**Concetti chiave da conoscere**:

| Concetto | Descrizione |
|----------|-------------|
| **Reverse proxy** | Riceve una richiesta e la inoltra a un altro servizio interno, restituendo la risposta al client |
| **Routing per path** | `/api/*` → backend, `/*` → frontend |
| **Blocco `location`** | Direttiva nel file `nginx.conf` che definisce la regola di routing per un path |

**Esempio di configurazione minima**:

```nginx
server {
    listen 80;

    location /api/ {
        proxy_pass http://backend:8000/;
    }

    location / {
        proxy_pass http://frontend:80/;
    }
}
```

**Come si collega**: è il "cancello d'ingresso" davanti a tutti gli altri servizi. Tutti i container sono in rete privata Docker; solo Nginx espone una porta verso l'esterno.

---

## Docker e Docker Compose

**Cos'è**: Docker è una piattaforma per eseguire applicazioni in **container** isolati. Docker Compose coordina più container come un unico sistema.

**Perché è nel progetto**: ogni servizio gira in un container separato con le proprie dipendenze. Non occorre installare niente sul computer host — `docker-compose up` avvia tutto. L'ambiente è identico su qualsiasi macchina.

**Concetti chiave da conoscere**:

| Concetto | Descrizione |
|----------|-------------|
| **Dockerfile** | Istruzioni per costruire l'immagine di un container (es. "parti da Python 3.12, copia il codice, installa le dipendenze") |
| **docker-compose.yml** | Definisce tutti i servizi, le loro relazioni, le reti e i volumi |
| **Network Docker** | I container comunicano tra loro usando il nome del servizio come hostname (es. `http://backend:8000`) |
| **Volume** | Cartella condivisa tra host e container — fondamentale per il DB, per non perdere dati al riavvio |
| **Variabili d'ambiente** | Configurazioni sensibili (password, chiavi) passate al container tramite file `.env` |

**Come si collega**: Docker Compose è l'impalcatura che tiene insieme tutti gli altri componenti. Senza di esso ogni servizio andrebbe avviato manualmente e configurato a mano.

---

## Tecnologie aggiuntive — Livello 1+

### MongoDB — Database NoSQL documentale

**Cos'è**: database non relazionale che salva i dati come documenti JSON (chiamati BSON internamente).

**Quando usarlo**: quando i dati non hanno uno schema rigido, o si tratta di log, eventi, dati semi-strutturati con campi variabili per ogni record.

**Confronto con PostgreSQL**:

| | PostgreSQL | MongoDB |
|--|-----------|---------|
| Struttura dati | Righe in tabelle | Documenti JSON |
| Schema | Rigido (definito con migrazioni) | Flessibile (ogni documento può avere campi diversi) |
| Relazioni | JOIN espliciti tra tabelle | Embedding (documenti annidati) o reference |
| Linguaggio query | SQL | MQL — MongoDB Query Language |

---

### Redis — Database NoSQL chiave-valore

**Cos'è**: database in-memory estremamente veloce che funziona come dizionario chiave → valore.

**Quando usarlo**: cache di dati costosi da calcolare, contatori, sessioni temporanee, classifiche (sorted set), code semplici.

**Differenza chiave**: Redis lavora in memoria RAM → è molto più veloce di PostgreSQL per letture/scritture semplici, ma i dati non sono persistenti per default.

---

## Tecnologie aggiuntive — Livello 2

### JWT — JSON Web Token

**Cos'è**: standard aperto per trasmettere informazioni tra due parti come oggetto JSON firmato digitalmente.

**Flusso di autenticazione**:

```
1. Browser → POST /api/auth/login  { username, password }
2. Backend verifica le credenziali nel DB
3. Backend crea un token JWT: { user_id, role, exp } firmato con una chiave segreta
4. Browser riceve il token e lo salva (es. localStorage)
5. Browser → GET /api/protected   Header: Authorization: Bearer <token>
6. Backend verifica la firma del token → 200 OK  oppure  401 Unauthorized
```

**Perché è sicuro**: il token è firmato con una chiave che solo il server conosce. Chiunque può leggerne il contenuto, ma non può modificarlo senza invalidare la firma.

---

### Message Queue (RabbitMQ / Redis Pub-Sub)

**Cos'è**: sistema di messaggistica asincrona tra servizi.

**Perché si usa**: quando un'operazione è lenta o non deve bloccare la risposta al client (es. inviare una email, aggiornare statistiche), oppure quando due backend devono comunicare senza accoppiarsi direttamente.

```
Flusso asincrono:
  backend-a  →  pubblica evento  →  [Coda]  →  backend-b consuma e processa
```

| | Redis Pub/Sub | RabbitMQ |
|--|--------------|---------|
| Semplicità setup | Alta | Media |
| Persistenza messaggi | No (fire-and-forget) | Sì |
| Routing avanzato | No | Sì (exchange, binding) |

---

### WebSocket

**Cos'è**: protocollo di comunicazione bidirezionale e persistente tra browser e server.

**Differenza con HTTP**:

| | HTTP | WebSocket |
|--|------|-----------|
| Connessione | Una per richiesta (stateless) | Persistente |
| Chi può inviare dati | Solo il client (richiesta) | Entrambi in qualsiasi momento |
| Use case | Lettura/scrittura dati | Notifiche live, chat, aggiornamenti real-time |

**Come si usa in FastAPI + Angular**:
- FastAPI: endpoint con parametro `websocket: WebSocket`
- Angular: `new WebSocket(url)` oppure `webSocket()` da RxJS
