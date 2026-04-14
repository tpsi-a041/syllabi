# Temi Proposti

Ogni coppia sceglie **un tema** tra quelli elencati di seguito, oppure propone un tema personalizzato (vedi fondo pagina).

> La scelta del tema deve essere comunicata al docente entro il **Giorno 2**, insieme al livello scelto e a una breve motivazione scritta.

---

## Come scegliere un tema

- Il tema deve avere abbastanza dominio da giustificare almeno **3 entità** nel database relazionale
- Scegliete qualcosa che conoscete: è più facile progettare qualcosa che capite
- L'estetica grafica non è valutata — contano l'architettura e la funzionalità

---

## 1. Biblioteca / Gestione libri

**Descrizione**: sistema per gestire il catalogo di una biblioteca, i prestiti e gli utenti registrati.

**Entità minime**: `Libro`, `Utente`, `Prestito`

**Funzionalità obbligatorie:**
- Visualizzare il catalogo dei libri con ricerca per titolo, autore o genere
- Registrare un nuovo utente
- Creare, consultare e restituire un prestito
- Mostrare i prestiti attivi di un utente
- Un libro non può essere prestato se è già in prestito

**Idee per Livello 1/2:** storico ricerche in MongoDB, notifiche di scadenza prestito via WebSocket, autenticazione JWT con ruoli (utente / bibliotecario)

---

## 2. Prenotazione campi / strutture

**Descrizione**: sistema per prenotare spazi sportivi o sale (es. campi da calcio, campi da tennis, sale riunioni).

**Entità minime**: `Struttura`, `Campo`, `Fascia oraria`, `Prenotazione`, `Utente`

**Funzionalità obbligatorie:**
- Visualizzare la disponibilità di un campo per una data specifica
- Creare una prenotazione per una fascia oraria
- Modificare o cancellare una propria prenotazione
- Impedire sovrapposizioni di prenotazione sulla stessa fascia
- Lista delle prenotazioni future di un utente

**Idee per Livello 1/2:** cache Redis per le strutture più cercate, calendario real-time via WebSocket, ruoli utente / gestore

---

## 3. E-commerce semplice

**Descrizione**: negozio online con catalogo prodotti, carrello e gestione ordini.

**Entità minime**: `Prodotto`, `Categoria`, `Ordine`, `RigaOrdine`, `Utente`

**Funzionalità obbligatorie:**
- Catalogo prodotti navigabile con filtro per categoria
- Aggiunta e rimozione di prodotti dal carrello
- Checkout: creazione di un ordine a partire dal carrello
- Storico degli ordini per utente
- Aggiornamento della disponibilità del prodotto dopo un ordine

**Idee per Livello 1/2:** autenticazione JWT, storico visualizzazioni prodotti in MongoDB, notifiche stato ordine via WebSocket

---

## 4. Sistema ticket / help desk

**Descrizione**: piattaforma per aprire e gestire richieste di supporto.

**Entità minime**: `Ticket`, `Commento`, `Categoria`, `Utente`

**Funzionalità obbligatorie:**
- Un utente apre un ticket con titolo, descrizione e categoria
- Il ticket ha stati: `aperto`, `in_lavorazione`, `chiuso`
- Aggiunta di commenti a un ticket da parte dell'utente o dell'operatore
- Filtro ticket per stato, categoria e utente
- Un operatore può prendere in carico e chiudere un ticket

**Idee per Livello 1/2:** JWT con ruoli (utente / operatore), notifiche in tempo reale dei cambi di stato via WebSocket, log attività in MongoDB

---

## 5. Agenda condivisa / Team planner

**Descrizione**: calendario condiviso per tenere traccia di eventi e task di un gruppo di persone.

**Entità minime**: `Utente`, `Gruppo`, `Evento`, `Task`

**Funzionalità obbligatorie:**
- Un utente può creare un gruppo e invitare altri
- Creazione di eventi con data, ora, descrizione e responsabile
- Creazione di task con data di scadenza e stato (da fare / fatto)
- Vista lista eventi/task ordinati per data
- Utenti del gruppo vedono tutti gli eventi del gruppo

**Idee per Livello 1/2:** aggiornamenti real-time via WebSocket, reminder con Redis, autenticazione JWT

---

## 6. Social delle recensioni

**Descrizione**: sito dove gli utenti publicano e leggono recensioni di film, libri, videogiochi o ristoranti.

**Entità minime**: `Item` (filmico/libro/ecc.), `Recensione`, `Utente`, `Tag`

**Funzionalità obbligatorie:**
- Registrazione e login utente
- Pubblicazione di una recensione con voto (1–5 stelle) e testo
- Un utente può pubblicare al massimo una recensione per item
- Calcolo del voto medio lato backend
- Ricerca per nome, tag o fascia di voto

**Idee per Livello 1/2:** storico visualizzazioni in MongoDB, classifica top-10 in Redis, feed novità in tempo reale

---

## 7. Habit Tracker (tracker di abitudini)

**Descrizione**: applicazione per registrare e monitorare abitudini quotidiane.

**Entità minime**: `Utente`, `Abitudine`, `Completamento`

**Funzionalità obbligatorie:**
- Un utente definisce le proprie abitudini (nome, frequenza: giornaliera/settimanale)
- Ogni giorno l'utente può segnare un'abitudine come completata
- Dashboard con streak corrente (giorni consecutivi) per ogni abitudine
- Storico completamenti per settimana e mese
- Possibilità di archiviare un'abitudine senza cancellarla

**Idee per Livello 1/2:** autenticazione JWT, statistiche aggregate in MongoDB, notifiche di promemoria

---

## 8. Piattaforma quiz / sondaggi

**Descrizione**: sistema per creare quiz a risposta multipla e raccogliere i risultati.

**Entità minime**: `Quiz`, `Domanda`, `Opzione`, `Risposta`, `Utente`

**Funzionalità obbligatorie:**
- Un utente crea un quiz con più domande a risposta multipla
- Altri utenti completano il quiz
- Calcolo automatico del punteggio a fine quiz
- Classifica (leaderboard) per quiz
- Un utente non può rispondere due volte allo stesso quiz

**Idee per Livello 1/2:** risultati in tempo reale via WebSocket durante quiz live, statistiche per domanda (% di risposte corrette) in MongoDB

---

## Proposta tema personalizzato

È possibile proporre un tema diverso da quelli elencati. La proposta deve essere **approvata dal docente**.

### Come proporlo (entro il Giorno 2)

Consegnate un breve documento (anche nel corpo di una email o issue GitHub) con:

1. **Nome del tema**
2. **Descrizione** (2-3 righe: cos'è, a cosa serve, chi lo userebbe)
3. **Entità principali** nel database (almeno 3)
4. **Funzionalità principali** (almeno 5)
5. **Motivazione** della scelta

Il docente risponde entro la mattina del **Giorno 3**.

> Un tema personalizzato non garantisce un voto più alto. Conta la qualità dell'implementazione e della comprensione, non la complessità del dominio.
