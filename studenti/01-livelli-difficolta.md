# Livelli di Difficoltà

Ogni coppia sceglie **un livello** entro il Giorno 2. Il livello scelto determina il **voto massimo raggiungibile** (cap) e i componenti architetturali obbligatori.

---

## Livello 0 — Architettura base

**Voto massimo: 7 / 10**

### Componenti obbligatori

| Servizio Docker | Tecnologia | Ruolo |
|----------------|-----------|-------|
| `frontend` | Angular | Interfaccia utente, routing lato client, chiamate HTTP al backend |
| `backend` | Python / FastAPI | Business logic, API REST |
| `db` | PostgreSQL | Persistenza dati relazionale |
| `gateway` | Nginx | Punto di ingresso unico, reverse proxy |

### Diagramma architetturale

```
                    Browser
                       │
                       ▼
              ┌─────────────────┐
              │      Nginx      │  ← porta 80 (unico punto di accesso)
              │   (gateway)     │
              └────────┬────────┘
                       │
           ┌───────────┴────────────┐
           │                        │
        /api/*                     /*
           │                        │
           ▼                        ▼
  ┌─────────────────┐    ┌──────────────────┐
  │    FastAPI      │    │     Angular      │
  │   (backend)     │    │   (frontend)     │
  └────────┬────────┘    └──────────────────┘
           │
           ▼
  ┌─────────────────┐
  │   PostgreSQL    │
  │      (db)       │
  └─────────────────┘
```

### Requisiti minimi tecnici

- [ ] `docker-compose.yml` con tutti e quattro i servizi
- [ ] Backend FastAPI con almeno **5 endpoint** REST (almeno un GET, POST, PUT/PATCH, DELETE)
- [ ] Database con almeno **3 tabelle** collegate da relazioni (chiavi esterne)
- [ ] Frontend Angular con almeno **3 route** distinte e chiamate HTTP reali al backend
- [ ] Nginx configurato come reverse proxy: `/api/*` → backend, `/*` → frontend
- [ ] Variabili sensibili (password DB, secret key) in file `.env`, **non committate** nel repository
- [ ] File `.env.example` con i nomi delle variabili (senza valori reali)

---

## Livello 1 — Multi-backend + NoSQL

**Voto massimo: 9 / 10**

Estende il Livello 0. Tutti i requisiti del Livello 0 rimangono validi.

### Componenti aggiuntivi

| Servizio Docker | Tecnologia | Ruolo |
|----------------|-----------|-------|
| `backend-b` | Python / FastAPI | Secondo dominio applicativo separato (es. notifiche, statistiche, log attività) |
| `db-nosql` | MongoDB **oppure** Redis | Persistenza dati non relazionale |

### Diagramma architetturale

```
                    Browser
                       │
                       ▼
              ┌─────────────────┐
              │      Nginx      │  ← porta 80
              │   (gateway)     │
              └────────┬────────┘
                       │
         ┌─────────────┼──────────────┐
         │             │              │
      /api/a/*      /api/b/*          /*
         │             │              │
         ▼             ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│   FastAPI    │ │   FastAPI    │ │   Angular    │
│  (backend-a) │ │  (backend-b) │ │  (frontend)  │
└──────┬───────┘ └──────┬───────┘ └──────────────┘
       │                │
       ▼                ▼
┌──────────────┐ ┌──────────────┐
│  PostgreSQL  │ │ MongoDB/Redis│
│    (db)      │ │  (db-nosql)  │
└──────────────┘ └──────────────┘
```

### Requisiti aggiuntivi

- [ ] Secondo backend con almeno **3 endpoint** dedicati a un sotto-dominio distinto
- [ ] Il DB NoSQL deve essere **effettivamente usato** dal secondo backend (non è un placeholder)
- [ ] Nginx aggiornato per fare routing verso entrambi i backend
- [ ] Il frontend consuma API di **entrambi** i backend
- [ ] I due backend **non comunicano direttamente** tra di loro (il flusso passa sempre dal frontend o dal gateway)

### Quale DB NoSQL scegliere?

| | MongoDB | Redis |
|--|---------|-------|
| **Dati** | Documenti JSON semi-strutturati | Coppie chiave-valore in memoria |
| **Caso d'uso tipico** | Log, storico eventi, dati con schema variabile | Cache, contatori, sessioni, code semplici |
| **Esempio nel progetto** | Storico ricerche, profili estesi, log attività | Top-N real-time, rate limiting, sessioni |

---

## Livello 2 — Feature avanzata

**Voto massimo: 10 / 10**

Estende il Livello 1. Tutti i requisiti del Livello 1 rimangono validi.  
Aggiungete **almeno una** delle opzioni seguenti. Potete aggiungerne più d'una per rafforzare il progetto.

---

### Opzione A — Autenticazione JWT

Un sistema di login con JSON Web Token:

- Endpoint di login (`POST /api/a/auth/login`) che verifica le credenziali e restituisce un token JWT
- Middleware nel backend che verifica il token su ogni rotta protetta
- Il frontend salva il token (es. `localStorage`) e lo include in ogni richiesta nell'header `Authorization: Bearer <token>`
- Almeno due ruoli distinti (es. `user` / `admin`) con accesso differenziato a risorse o operazioni

```
Flusso:
  Browser → POST /api/a/auth/login { username, password }
         ← 200 { token: "eyJ..." }

  Browser → GET /api/a/protected  + Header: Authorization: Bearer eyJ...
  Backend →  verifica firma JWT
         ← 200 OK  oppure  401 Unauthorized
```

---

### Opzione B — Message Queue (comunicazione asincrona)

I due backend comunicano tramite una coda di messaggi, senza chiamarsi direttamente:

| Tecnologia | Quando sceglierla |
|------------|-------------------|
| **Redis Pub/Sub** | Già presente se avete scelto Redis come NoSQL; semplice da aggiungere |
| **RabbitMQ** | Più robusto, con persistenza dei messaggi e routing avanzato |

```
Flusso:
  backend-a  →  pubblica messaggio sulla coda  →  [Queue]
                                                      │
                                                      ▼
                                              backend-b  (consuma e processa)
```

---

### Opzione C — WebSocket (real-time)

Una funzionalità in tempo reale tra browser e backend:

- Il backend espone un endpoint WebSocket (FastAPI supporta nativamente `WebSocket`)
- Il frontend Angular usa `WebSocketSubject` di RxJS per connettersi
- Esempi applicativi: notifiche live, aggiornamento dati senza refresh, contatore in tempo reale, chat

---

### Opzione D — Pipeline CI/CD con GitHub Actions

Automazione di build e test ad ogni push:

- File `.github/workflows/ci.yml` nel repository
- Step: checkout → lint Python (es. `ruff` o `flake8`) → test backend (`pytest`) → build Angular (`ng build`)
- Badge di stato nel README del progetto

---

## Riepilogo livelli

| Componente | Livello 0 | Livello 1 | Livello 2 |
|-----------|:---------:|:---------:|:---------:|
| PostgreSQL | ✓ | ✓ | ✓ |
| FastAPI (1 backend) | ✓ | ✓ | ✓ |
| Angular | ✓ | ✓ | ✓ |
| Nginx API Gateway | ✓ | ✓ | ✓ |
| Docker Compose | ✓ | ✓ | ✓ |
| MongoDB o Redis | | ✓ | ✓ |
| Secondo backend FastAPI | | ✓ | ✓ |
| Feature avanzata (≥ 1 tra A/B/C/D) | | | ✓ |
| **Voto massimo raggiungibile** | **7** | **9** | **10** |
