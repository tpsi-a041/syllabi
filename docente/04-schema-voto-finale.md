# Schema Voto Finale

---

## Formula

```
Voto finale (lordo) = (Progettazione × 0.20) + (Implementazione × 0.50) + (Presentazione × 0.30)
```

Dove ogni fase ha un punteggio da 1 a 10.

Il voto finale lordo viene poi confrontato con il **cap del livello scelto**:

| Livello scelto | Cap massimo |
|:--------------:|:-----------:|
| 0 | **7** |
| 1 | **9** |
| 2 | **10** |

```
Voto finale = min(voto_lordo, cap_livello)
```

Il voto finale viene arrotondato al mezzo punto più vicino (es. 6.7 → 7, 6.2 → 6).

---

## Note sul cap

Il cap si applica al **voto finale composto**, non ai punteggi delle singole fasi. Questo significa che:
- Una coppia di Livello 0 può ottenere 10/10 in ogni singola fase
- Ma il voto finale non supererà 7
- La scelta del livello è quindi una scelta strategica: un progetto di Livello 0 eccellente vale meno di un progetto di Livello 1 buono

Il cap incentiva ad alzare il livello, ma non penalizza chi, avendo scelto un livello superiore, lo esegue in modo incompleto: viene semplicemente valutato sul lavoro effettivamente prodotto.

---

## Esempi numerici

### Esempio 1 — Livello 0, ottima esecuzione

| Fase | Punteggio fase | Peso | Contributo |
|------|:--------------:|:----:|:----------:|
| Progettazione | 9 | 20% | 1.80 |
| Implementazione | 8 | 50% | 4.00 |
| Presentazione | 9 | 30% | 2.70 |
| **Totale lordo** | | | **8.50** |
| **Cap Livello 0** | | | **7** |
| **Voto finale** | | | **7** |

---

### Esempio 2 — Livello 1, buona esecuzione

| Fase | Punteggio fase | Peso | Contributo |
|------|:--------------:|:----:|:----------:|
| Progettazione | 8 | 20% | 1.60 |
| Implementazione | 7 | 50% | 3.50 |
| Presentazione | 8 | 30% | 2.40 |
| **Totale lordo** | | | **7.50** |
| **Cap Livello 1** | | | **9** |
| **Voto finale** | | | **7.5 → 8** |

---

### Esempio 3 — Livello 1, progettazione forte ma implementazione debole

| Fase | Punteggio fase | Peso | Contributo |
|------|:--------------:|:----:|:----------:|
| Progettazione | 9 | 20% | 1.80 |
| Implementazione | 5 | 50% | 2.50 |
| Presentazione | 6 | 30% | 1.80 |
| **Totale lordo** | | | **6.10** |
| **Cap Livello 1** | | | **9** |
| **Voto finale** | | | **6** |

---

### Esempio 4 — Livello 2, esecuzione eccellente

| Fase | Punteggio fase | Peso | Contributo |
|------|:--------------:|:----:|:----------:|
| Progettazione | 9 | 20% | 1.80 |
| Implementazione | 9 | 50% | 4.50 |
| Presentazione | 9 | 30% | 2.70 |
| **Totale lordo** | | | **9.00** |
| **Cap Livello 2** | | | **10** |
| **Voto finale** | | | **9** |

---

### Esempio 5 — Livello 2, esecuzione massima

| Fase | Punteggio fase | Peso | Contributo |
|------|:--------------:|:----:|:----------:|
| Progettazione | 10 | 20% | 2.00 |
| Implementazione | 10 | 50% | 5.00 |
| Presentazione | 10 | 30% | 3.00 |
| **Totale lordo** | | | **10.00** |
| **Cap Livello 2** | | | **10** |
| **Voto finale** | | | **10** |

---

### Esempio 6 — Voto individuale alla presentazione (coppia sbilanciata)

Se durante il colloquio orale emerge una differenza evidente di contributo, il punteggio della Fase 3 può essere differenziato individualmente.

| Studente | Prog. (coppia) | Impl. (coppia) | Pres. (individuale) | Lordo | Cap L1 | **Voto** |
|---------|:--------------:|:--------------:|:-------------------:|:-----:|:------:|:-------:|
| Studente A | 8 (→ 1.60) | 7 (→ 3.50) | 8 (→ 2.40) | 7.50 | 9 | **8** |
| Studente B | 8 (→ 1.60) | 7 (→ 3.50) | 4 (→ 1.20) | 6.30 | 9 | **6** |

---

## Foglio di calcolo per tutte le coppie

| Coppia | Livello | Prog `/10` | Impl `/10` | Pres A `/10` | Pres B `/10` | Lordo A | Lordo B | Cap | **Voto A** | **Voto B** |
|--------|:-------:|:----------:|:----------:|:------------:|:------------:|:-------:|:-------:|:---:|:----------:|:----------:|
| | | | | | | | | | | |
| | | | | | | | | | | |
| | | | | | | | | | | |
| | | | | | | | | | | |

**Formula**:
```
Lordo = (Prog × 0.20) + (Impl × 0.50) + (Pres × 0.30)
Voto  = min(Lordo, Cap)  →  arrotondato al mezzo punto
```
