# Template Diario di Lavoro

Il diario è **obbligatorio**. Va compilato ad ogni sessione di lavoro, anche sessioni brevi.

Compilarlo richiede meno di 5 minuti per sessione — tenetelo aperto mentre lavorate.

---

## Come usarlo

1. Create il file `docs/diary.md` nel vostro repository
2. Ad ogni sessione aggiungete una nuova voce **in cima** al file (le sessioni più recenti stanno in cima)
3. Compilate tutti i campi — anche quelli dove la risposta è "bloccati su X, ancora non risolto"

---

## Template

Copiate questo blocco e riempitelo per ogni sessione:

```markdown
## Sessione — [DATA] — [Nome Studente A] / [Nome Studente B]

### Obiettivo della sessione
<!-- Cosa volevate fare oggi? (anche 1 riga) -->

### Fatto
<!-- Cosa avete effettivamente completato?
     Siate specifici: "implementato endpoint GET /books con paginazione"
     non "lavorato sul backend" -->

### Prompt AI usati (principali)

| Prompt (breve descrizione) | Strumento | Cosa ha prodotto |
|---------------------------|-----------|-----------------|
| | | |

### Cosa ha funzionato
<!-- Cosa vi ha sorpreso positivamente, cosa l'AI ha generato bene, cosa avete capito che prima non era chiaro -->

### Problemi riscontrati
<!-- Errori, blocchi, incomprensioni.
     "Non capivamo X, abbiamo chiesto all'AI e ora capiamo" è un'informazione valida. -->

### Come li avete risolti
<!-- Come avete superato i problemi. Se non li avete risolti ancora, scrivete "aperto" -->

### Prossima sessione
<!-- Cosa fate la prossima volta? (vi aiuta a ricominciare velocemente) -->

---
```

---

## Esempio compilato

```markdown
## Sessione — 22/04/2026 — Mario Rossi / Giulia Bianchi

### Obiettivo della sessione
Implementare l'endpoint POST /users nel backend e testarlo con curl.

### Fatto
- Scritto il modello SQLAlchemy `User` (id, nome, email, password_hash, created_at)
- Scritto schema Pydantic `UserCreate` (input) e `UserResponse` (output, senza password)
- Implementato endpoint `POST /users` con hashing bcrypt tramite passlib
- Testato con curl: funziona, restituisce 201 con l'id dell'utente creato

### Prompt AI usati (principali)

| Prompt (breve descrizione) | Strumento | Cosa ha prodotto |
|---------------------------|-----------|-----------------|
| Modello SQLAlchemy User con i campi richiesti | GitHub Copilot | Buono — aggiunto manualmente campo `created_at` che aveva dimenticato |
| Schema Pydantic separato per input e output | ChatGPT | Ottimo — capito la differenza tra UserCreate e UserResponse |
| Come fare hash bcrypt in FastAPI | ChatGPT | Funziona con `passlib[bcrypt]` |

### Cosa ha funzionato
L'AI ha generato subito il codice corretto per bcrypt. Capito perché si usano due schemi Pydantic separati: non vuoi mai restituire la password (neanche hashata) nella risposta.

### Problemi riscontrati
Errore `ModuleNotFoundError: No module named 'passlib'` al primo run del container.

### Come li avete risolti
Aggiunto `passlib[bcrypt]` al `requirements.txt` e ricostruito il container con `docker-compose build backend`.

### Prossima sessione
- Implementare GET /users/{id} e gestione 404
- Iniziare il componente Angular per la registrazione utente

---
```

---

## Note

- **Non cancellate mai sessioni precedenti** — il diario mostra il percorso, non solo il risultato finale
- **Siate onesti** — "siamo stati bloccati 2 ore su un errore Docker" è un'informazione preziosa, non una penalità
- **Un diario vuoto o compilato tutto nell'ultimo giorno** è facilmente riconoscibile e penalizza la valutazione
- **Entrambi i componenti della coppia** devono contribuire al diario — indicate sempre chi era presente nella sessione
