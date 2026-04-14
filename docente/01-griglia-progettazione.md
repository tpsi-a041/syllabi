# Griglia di Valutazione — Fase 1: Progettazione

**Peso sul voto finale**: 20%  
**Punteggio massimo di fase**: 10  
**Contributo al voto finale**: punteggio_fase × 0.2

Il punteggio di questa fase contribuisce al voto complessivo. Il cap per livello (7/9/10) si applica al **voto finale**, non al punteggio di ogni singola fase.

---

## Criteri di valutazione

La progettazione è valutata su **5 criteri**. Ogni criterio ha un peso nella fase.

| Criterio | Peso nella fase |
|----------|:--------------:|
| C1 — Completezza del documento | 20% |
| C2 — Qualità del diagramma architetturale | 25% |
| C3 — Schema ER e/o schema NoSQL | 25% |
| C4 — Specifica API | 20% |
| C5 — Wireframe e motivazione tecnica | 10% |

**Formula**: `punteggio_fase = (C1×0.20 + C2×0.25 + C3×0.25 + C4×0.20 + C5×0.10)` su scala 1–10

---

## Descrittori per punteggio

### C1 — Completezza del documento

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Tutti i deliverable richiesti sono presenti e ben strutturati (diagramma, ER, spec API, wireframe, motivazione). Per Livello 1+: presente anche lo schema NoSQL. Il documento è chiaramente navigabile. |
| **7–8** | Tutti i deliverable principali sono presenti. Qualche sezione è incompleta o poco dettagliata, ma il quadro complessivo è chiaro. |
| **6** | La maggior parte dei deliverable è presente. Manca qualche elemento secondario o una sezione è molto sintetica. |
| **4–5** | Mancano uno o più deliverable principali, oppure quelli presenti sono molto superficiali. |
| **1–3** | Documento molto lacunoso: mancano più deliverable principali. Il documento non consente di valutare la comprensione dell'architettura. |

---

### C2 — Qualità del diagramma architetturale

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Il diagramma mostra tutti i servizi Docker con nome e tecnologia. Le frecce indicano chiaramente le relazioni (chi chiama chi). Le porte esposte all'esterno sono indicate. Per Livello 1+: entrambi i backend e il DB NoSQL sono presenti e correttamente posizionati. |
| **7–8** | Il diagramma è corretto nella struttura ma mancano alcuni dettagli (es. porte non indicate, nome di un servizio assente). |
| **6** | Il diagramma è presente ma ha imprecisioni: un servizio mancante, relazioni non chiare, o il flusso non è leggibile immediatamente. |
| **4–5** | Il diagramma è molto schematico o impreciso: mostra solo alcuni componenti o le relazioni sono sbagliate. |
| **1–3** | Diagramma assente o incomprensibile. |

---

### C3 — Schema ER e/o schema NoSQL

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Lo schema ER mostra tutte le tabelle con attributi, PK, FK e cardinalità delle relazioni. Per Livello 1+: presente anche lo schema NoSQL con struttura dei documenti/chiavi e motivazione della scelta. |
| **7–8** | Schema ER corretto e completo nelle tabelle principali. Qualche relazione secondaria non è definita. (L1+): schema NoSQL presente ma con qualche imprecisione. |
| **6** | Schema ER con le tabelle principali ma mancano FK o cardinalità. (L1+): schema NoSQL molto schematico. |
| **4–5** | Schema ER incompleto (tabelle mancanti o nessuna relazione definita). |
| **1–3** | Schema assente o con errori strutturali gravi (es. nessuna chiave primaria definita). |

---

### C4 — Specifica API

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Tutti gli endpoint pianificati sono elencati con metodo HTTP, URL, descrizione, struttura del body (se POST/PUT) e risposta attesa. Per Livello 1+: gli endpoint di entrambi i backend sono presenti. |
| **7–8** | Gli endpoint principali sono elencati. Qualche campo mancante (es. struttura del body non specificata per alcuni endpoint). |
| **6** | Lista di endpoint presente ma incompleta (mancano endpoint CRUD o i secondari). Formato non strutturato. |
| **4–5** | Solo una lista parziale di URL senza metodi HTTP o descrizioni. |
| **1–3** | Specifica assente o con solo 1–2 endpoint generici. |

---

### C5 — Wireframe e motivazione tecnica

| Punteggio | Descrittore |
|:---------:|-------------|
| **9–10** | Sono presenti schizzi/wireframe delle schermate principali con indicazione dei componenti Angular corrispondenti. La motivazione del tema e del livello è articolata e convincente. Per Livello 1+: motivazione specifica della scelta MongoDB vs Redis. |
| **7–8** | Wireframe presenti per le schermate principali. Motivazione presente ma sintetica. |
| **6** | Wireframe parziali o molto schematici. Motivazione generica ("abbiamo scelto X perché ci piaceva"). |
| **4–5** | Wireframe assenti o motivazione assente. Uno dei due è presente in modo molto superficiale. |
| **1–3** | Entrambi assenti. |

---

## Tabella di calcolo rapido

Usate questa tabella per prendere nota durante la valutazione:

| Coppia | C1 `/10` | C2 `/10` | C3 `/10` | C4 `/10` | C5 `/10` | **Punteggio fase** |
|--------|:--------:|:--------:|:--------:|:--------:|:--------:|:-----------------:|
| | | | | | | |
| | | | | | | |

**Formula**: `(C1×2 + C2×2.5 + C3×2.5 + C4×2 + C5×1) / 10`

**Contributo al voto finale**: `punteggio_fase × 0.2`
