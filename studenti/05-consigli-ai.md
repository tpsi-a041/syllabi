# Guida all'uso degli strumenti AI

L'AI è uno strumento potente. Questo documento vi dà strategie pratiche per usarla in modo efficace su questo progetto.

---

## Il principio base

> **Voi siete i senior developer. L'AI è il vostro junior.**
>
> Un buon senior non accetta il codice del junior senza leggerlo. Lo verifica, lo fa girare, capisce cosa fa, e se non va bene lo corregge.

L'AI può sbagliare. Può generare codice che:
- Non funziona (ma sembra plausibile)
- Funziona ma è insicuro (credenziali nel codice, CORS aperto su `*`, SQL injection)
- Funziona ma non fa quello che volevate

**Il vostro compito**: capire cosa ha generato, verificare che funzioni, e saper spiegare come funziona.

> Se non riuscite a spiegare un blocco di codice, **non lo inserite nel progetto**.

---

## Strumenti consigliati

| Strumento | Uso tipico |
|-----------|-----------|
| **GitHub Copilot** | Completamento inline nell'IDE, suggerimenti riga per riga |
| **ChatGPT / Claude** | Generazione di blocchi di codice, spiegazioni, debugging |
| **Cursor** | IDE con AI integrata, ottimo per modifiche su file interi o refactoring |
| **Perplexity / ricerca web** | Trovare documentazione aggiornata, confrontare approcci |

Potete usarli tutti insieme — sono strumenti complementari.

---

## Tipi di prompt

### 1. Prompt di generazione

Per generare codice da zero.

**Template**:
```
Sto costruendo [descrizione breve del progetto].
Usando [tecnologia], scrivi [cosa vuoi esattamente].
Il codice deve [requisiti specifici].
[Eventuali vincoli: non usare X, usa la versione Y, ecc.]
```

**Esempio — endpoint FastAPI**:
```
Sto costruendo un'API REST con FastAPI e SQLAlchemy (PostgreSQL).
Scrivi un endpoint GET /books che restituisce la lista di tutti i libri dal database,
con paginazione tramite parametri query "skip" e "limit".
Usa SQLAlchemy ORM, non SQL raw.
Includi il modello Pydantic per la risposta (id, title, author, available).
```

**Esempio — docker-compose**:
```
Scrivi un docker-compose.yml per un'applicazione con questi servizi:
- frontend: Angular, servito da Nginx, porta interna 80
- backend: FastAPI Python, porta interna 8000
- db: PostgreSQL 16, con volume persistente per i dati
- gateway: Nginx come reverse proxy, porta 80 esposta all'host
  - /api/* → backend:8000
  - /* → frontend:80
Aggiungi un healthcheck sul servizio db.
Usa variabili d'ambiente per le credenziali PostgreSQL.
```

---

### 2. Prompt di spiegazione

Per capire codice che non avete scritto voi (generato dall'AI o trovato online).

**Template**:
```
Spiega questo codice riga per riga.
In particolare voglio capire:
- [aspetto 1]
- [aspetto 2]

[codice da spiegare]
```

**Esempio**:
```
Spiega questo middleware FastAPI riga per riga.
In particolare voglio capire:
- come funziona la verifica del token JWT
- cosa succede se il token è scaduto o non valido
- cosa viene passato alla funzione che chiama questo middleware

[codice]
```

> **Regola pratica**: se dopo aver letto la spiegazione non riuscite ancora a spiegarlo a voce, chiedete all'AI di semplificare ulteriormente o di fare un esempio concreto.

---

### 3. Prompt di debugging

Per capire e risolvere un errore.

**Template**:
```
Ho questo errore:
[errore completo, incluso traceback se presente]

Ecco il codice rilevante:
[codice]

Mi aspettavo che facesse:
[comportamento atteso]

Cosa sta succedendo e come lo correggo?
```

> **Regola pratica**: incollate sempre il messaggio di errore **completo** — non solo l'ultima riga. Il traceback contiene informazioni fondamentali sulla causa dell'errore.

---

### 4. Prompt di revisione / sicurezza

Per far controllare codice già scritto o generato.

**Template**:
```
Revisiona questo codice e dimmi:
1. Ci sono problemi di sicurezza? (es. SQL injection, credenziali hardcoded, CORS troppo aperto)
2. Ci sono problemi di performance evidenti?
3. Il codice segue le best practice di [tecnologia]?

[codice]
```

---

## Errori comuni nell'uso dell'AI

### Copiare senza leggere

Copiare codice senza capirlo porta a:
- Errori impossibili da debuggare perché non sapete cosa sta facendo il codice
- Domande durante la presentazione a cui non saprete rispondere
- Codice insicuro inserito inconsapevolmente

**Soluzione**: per ogni blocco non banale generato dall'AI, chiedete all'AI stessa di spiegarlo prima di inserirlo.

---

### Prompt troppo vaghi

```
# ❌ Troppo vago
"Scrivi il backend"

# ✓ Specifico e utile
"Scrivi un endpoint FastAPI POST /users che:
 - riceve nome, email e password nel body (validati da Pydantic)
 - fa l'hash della password con bcrypt (libreria passlib)
 - salva l'utente in PostgreSQL tramite SQLAlchemy
 - restituisce 201 con l'id dell'utente creato
 - restituisce 409 se l'email è già presente nel database"
```

Più siete specifici, migliore è l'output. L'AI non indovina il vostro contesto se non glielo date.

---

### Non verificare il codice generato

L'AI può generare codice che:
- Usa librerie deprecate o inesistenti
- Ha bug logici non ovvi
- Non gestisce correttamente gli errori

**Soluzione**: runnate sempre il codice, leggete i log, testate i casi limite.

---

### Non avere un piano prima di chiedere all'AI

L'AI è molto più utile se voi avete già un'idea di cosa volete fare.

**Flusso di lavoro consigliato**:
1. Voi progettate l'architettura (Fase 1 del progetto)
2. Voi decidete cosa implementare step-by-step
3. Usate l'AI per implementare ogni singolo step
4. Verificate e correggete l'output prima di procedere al passo successivo

---

## Come tracciare l'uso dell'AI nel diario

Nel [diario di lavoro](06-template-diario.md) tenete traccia dei prompt principali che avete usato e dei risultati. Questo vi aiuta a:
- Riprodurre un risultato se qualcosa si rompe
- Ricordare le decisioni prese durante lo sviluppo
- Dimostrare al docente il processo che avete seguito

---

## Checklist prima della presentazione

Rileggete queste domande e assicuratevi di saperle rispondere a voce:

- [ ] Riuscite a spiegare il ruolo di ogni servizio nel `docker-compose.yml`?
- [ ] Riuscite a tracciare il percorso di una richiesta HTTP completa (browser → DB → risposta)?
- [ ] Riuscite a spiegare lo schema ER e perché è strutturato così?
- [ ] Riuscite a spiegare come Nginx fa il routing?
- [ ] (Livello 1+) Riuscite a spiegare perché MongoDB o Redis per quel caso d'uso?
- [ ] (Livello 2) Riuscite a spiegare come funziona la feature avanzata che avete implementato?
