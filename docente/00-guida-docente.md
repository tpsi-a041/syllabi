# Guida per il Docente

Questo documento raccoglie note operative, strategie didattiche e indicazioni per la gestione del progetto.

---

## Riepilogo struttura

| Parametro | Valore |
|-----------|--------|
| Organizzazione | Coppie |
| Durata | 1 mese (~20 giorni lavorativi) |
| Stack | Angular + FastAPI + PostgreSQL + Nginx + Docker Compose |
| Livelli | 0 (max 7) / 1 (max 9) / 2 (max 10) |
| Strumenti AI | Liberi (qualsiasi) |
| Scale di voto | 1–10 |
| Fasi | Progettazione 20% · Implementazione 50% · Presentazione 30% |

---

## Prima del Giorno 1 — Lezione introduttiva (1.5–2 ore)

### Parte 1 — Panoramica dello stack (30 min)
- Disegnate insieme in classe il diagramma architetturale del Livello 0
- Spiegate il ruolo di ogni componente con analogie che gli studenti già conoscono (es. "Nginx è come il centralino di un ufficio")
- Se avete un progetto demo già pronto, fare un `docker-compose up` live è molto efficace — anche se non spiegato nel dettaglio, crea la percezione di "questo è realizzabile"

### Parte 2 — AI e prompt engineering (30 min)
- Distinguete "fare fare all'AI" da "usare l'AI come strumento"
- Esercizio rapido in classe: date un prompt vago vs. un prompt specifico sullo stesso tema — confrontate gli output
- Enfatizzate la regola: "se non sai spiegarlo a voce, non lo metti nel progetto"
- Mostrate un esempio di codice insicuro generato dall'AI (es. credenziali hardcoded, CORS `*`) per sensibilizzare

### Parte 3 — Presentazione del progetto (30 min)
- Illustrate livelli, fasi, date e criteri di valutazione
- Mostrate le griglie di valutazione — la trasparenza aiuta la motivazione
- Tempo per domande

---

## Gestione giorno per giorno

### Giorni 1–2: Formazione coppie e scelta livello
- Lasciate agli studenti la libertà di scegliere il compagno (o assegnate voi se necessario)
- Raccogliete la comunicazione scritta (tema + livello + motivazione) entro fine Giorno 2
- Se arrivano proposte di tema personalizzato, valutate questi criteri:
  - Almeno 3 entità nel DB?
  - Abbastanza funzionalità per giustificare 5 endpoint?
  - Il dominio è comprensibile a entrambi gli studenti?

### Giorni 4–7: Fase di progettazione
- Non intervenite nel lavoro: osservate, rispondete a domande se interpellati
- Il documento di progetto di Giorno 7 *può* essere imperfetto — viene valutato per la comprensione dell'architettura al momento della consegna, non per perfezione tecnica

### Giorno 14: Checkpoint intermedio
Slot da 10 minuti per coppia. Domande guida:

- "Fatemi vedere il `docker-compose.yml` — quanti servizi avete configurato?"
- "Il `docker-compose up` funziona? Cosa succede quando lo eseguite?"
- "Mostratemi un endpoint che funziona — testiamolo"
- "Cosa vi ha bloccati finora? Come l'avete risolto?"
- "Cosa resta da fare? Vi sembra fattibile in 10 giorni?"

**Segnali di allarme** da gestire immediatamente:

| Segnale | Intervento suggerito |
|---------|---------------------|
| Repository vuoto o quasi | Chiedete di mostrare il lavoro locale; se non esiste, intervento urgente |
| `docker-compose up` non funziona e non sanno perché | Aiutarli a identificare l'errore; suggerire risorse specifiche |
| "Il codice è in locale, non abbiamo ancora pushato" | Ricordate che il repository è parte del deliverable; spingete a fare il push subito |
| Uno studente non sa cosa sta facendo l'altro | Chiedete a ciascuno di spiegare la parte dell'altro; discutete la divisione lavoro |
| Livello chiaramente sovrastimato | Suggerite di scendere a un livello inferiore — meglio un L0 funzionante che un L1 rotto |

### Giorni 26–27: Peer Review
Organizzate le coppie a coppie (A↔B, C↔D, ecc.) per il peer review. La scheda di feedback è descritta in `studenti/04-fasi-e-scadenze.md`. Non valuta il voto — serve a trovare problemi di deployment last-minute e a dare agli studenti una prospettiva esterna.

---

## Gestione della valutazione

### Fase 1 — Progettazione
Valutate il documento consegnato a fine Giorno 7. È normale che la progettazione venga parzialmente modificata durante l'implementazione — questo è atteso ed è una parte del processo. Non penalizzatelo se il progetto finisce diverso dal documento, a meno che la divergenza sia radicale e non spiegata.

Usate la [griglia progettazione](01-griglia-progettazione.md).

### Fase 2 — Implementazione
Effettuate la valutazione tecnica dopo la consegna del Giorno 25.

**Procedura di valutazione**:
1. `git clone` del repository
2. Copiate `.env.example` in `.env` con valori di test (es. password: `test1234`)
3. `docker-compose up --build`
4. Attendete l'avvio completo, leggete i log
5. Aprite il frontend nel browser
6. Testate gli endpoint principali (usate la Swagger UI del backend su `/docs` o curl)
7. Controllate il diario di lavoro in `docs/diary.md`

Usate la [griglia implementazione](02-griglia-implementazione.md).

### Fase 3 — Presentazione
Durante il colloquio ponete domande ad entrambi gli studenti, alternando e includendo **domande incrociate** (ogni studente risponde su parti sviluppate principalmente dall'altro).

Usate la [griglia presentazione](03-griglia-presentazione.md).

---

## Casi edge

### Coppia sbilanciata (un membro fa tutto)

Il colloquio orale incrociato è il principale meccanismo di rilevamento. Se uno studente non sa rispondere su nessuna parte del progetto, il voto individuale *può* essere differenziato.

> Il progetto è valutato per coppia, ma **il voto della presentazione può essere individuale** se emerge una differenza evidente di contributo.

Segnali nel diario di lavoro: tutte le sessioni riportano solo un nome, o c'è una divisione nettissima e rigida dei ruoli senza cross-contamination.

### Proposta di usare un framework diverso

Mantenete Angular e FastAPI come obbligatori. Gli studenti possono aggiungere librerie a loro scelta (es. Angular Material, SQLModel al posto di SQLAlchemy puro, Pydantic v2 settings) purché l'architettura architetturale richiesta sia rispettata.

### `docker-compose up` non funziona il giorno della consegna (Fase 2)

- Penalizzate il criterio "Avvio corretto" nella griglia ma non azzerate il voto di implementazione
- Valutate il codice prodotto, la qualità della struttura, la documentazione
- Se non funziona nemmeno al giorno della presentazione, accettate una demo parziale (es. solo backend con Swagger UI, o frontend con mock data)

### Studenti che hanno chiaramente fatto "vibe coding" (prompt → copia → incolla senza capire)

Non è un problema se hanno capito il codice *dopo* averlo generato. È un problema se non lo capiscono nemmeno in retrospettiva.

Il diario di lavoro e il colloquio orale sono gli strumenti di rilevamento. Domande efficaci per distinguere chi capisce da chi ha copiato:
- "Perché avete messo `backend` e `frontend` sullo stesso network Docker?"
- "Cosa succederebbe se toglieste questa riga dal `docker-compose.yml`?"
- "Questo endpoint restituisce 422 con questo input — perché?"
- "Come fa Nginx a sapere che `/api/` va al backend e non al frontend?"

---

## Note sulla lingua

I materiali degli studenti sono in italiano. Codice, README e documentazione API sono in inglese (consigliato), ma è libera scelta degli studenti. Durante il colloquio, il docente può fare domande in italiano su parti scritte in inglese — non è una penalità per chi ha scelto l'inglese.
