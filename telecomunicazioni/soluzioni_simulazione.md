# Soluzioni — Simulazione Esame di Recupero: Reti Capacitive

**Punteggio totale:** 60 punti — **Sufficienza:** 36/60

---

## Parte 1 — Vero o Falso (10 punti — 1 punto ciascuna)

1. **F** — Il condensatore non produce energia, la accumula e poi la restituisce.
2. **V** — Il dielettrico è per definizione il materiale isolante tra le due armature.
3. **F** — È il contrario: più le armature sono vicine, maggiore è la capacità. Aumentando la distanza, la capacità diminuisce.
4. **V** — L'unità di misura della capacità è il Farad (F).
5. **F** — In serie la capacità equivalente **diminuisce** (1/Ceq = 1/C1 + 1/C2 + ...). Aumenta invece nel parallelo.
6. **V** — Nel parallelo tutti i condensatori sono collegati agli stessi due morsetti, quindi hanno la stessa tensione.
7. **F** — Dopo 1τ il condensatore è carico solo al 63% circa, non al 100%. Si arriva a oltre il 99% dopo 5τ.
8. **V** — Durante la carica la tensione sul condensatore sale e si oppone sempre di più al generatore, quindi la corrente scende progressivamente fino quasi a zero.
9. **F** — Una resistenza maggiore rallenta la carica (τ = R·C aumenta), non la velocizza.
10. **V** — La formula dell'energia è E = ½ · C · V²: la tensione compare al quadrato, quindi ha un effetto molto forte sull'energia.

---

## Parte 2 — Scelta multipla (12 punti — 1,5 punti ciascuna)

1. **b)** Due armature conduttrici separate da un dielettrico — è la definizione base del condensatore.
2. **b)** C = Q / V — formula fondamentale della capacità.
3. **c)** μF, nF, pF — il Farad "intero" è un'unità enorme, raramente usata nella pratica.
4. **c)** Diminuisce — in serie la capacità equivalente è sempre minore della più piccola capacità presente nel collegamento.
5. **b)** Aumenta — in parallelo le capacità si sommano semplicemente (Ceq = C1 + C2 + C3).
6. **b)** τ = R · C — formula della costante di tempo.
7. **d)** 5τ — dopo 5 costanti di tempo il condensatore ha superato il 99% della carica finale, quindi si considera praticamente completo.
8. **b)** La carica — perché in serie la corrente (e quindi la carica che si accumula) è la stessa in ogni punto del circuito. La tensione invece si divide.

---

## Parte 3 — Domande aperte brevi (18 punti — 3 punti ciascuna)

Criterio di correzione: 1 punto per ogni concetto chiave presente nella risposta (anche se espresso con parole diverse dalle seguenti).

**1. Cos'è un condensatore e a cosa serve**
Concetti attesi: è formato da due armature conduttrici separate da un dielettrico (isolante); accumula energia elettrica sotto forma di campo elettrico; non produce energia, la immagazzina e poi la restituisce.

**2. Rigidità dielettrica**
Concetti attesi: è la tensione massima che il materiale isolante (dielettrico) riesce a sopportare; se viene superata il dielettrico si rompe, si crea una scarica e il condensatore si danneggia.

**3. Da cosa dipende la capacità**
Risposta attesa (3 fattori, 1 punto ciascuno):
- superficie delle armature (più grande = più capacità);
- distanza tra le armature (più vicine = più capacità);
- tipo di materiale dielettrico usato.

**4. Serie vs parallelo**
Concetti attesi: in serie la capacità equivalente **diminuisce** (è sempre minore della più piccola capacità del gruppo); in parallelo la capacità equivalente **aumenta** (le capacità si sommano). Punto bonus concettuale se lo studente aggiunge che in serie la carica è uguale su tutti mentre in parallelo è la tensione a essere uguale.

**5. Carica del condensatore in un circuito RC**
Concetti attesi: la tensione sul condensatore parte da 0 V e sale progressivamente fino ad avvicinarsi alla tensione del generatore; la corrente parte massima e diminuisce progressivamente fino quasi ad annullarsi. La carica non è istantanea.

**6. Costante di tempo τ**
Concetti attesi: τ = R · C; indica quanto velocemente il condensatore si carica o si scarica; più è piccola più il processo è veloce, più è grande più è lento.

---

## Parte 4 — Esercizi numerici (20 punti — 5 punti ciascuno)

Criterio: 2 punti per la formula corretta, 2 punti per la sostituzione corretta dei dati, 1 punto per il risultato finale (con unità di misura).

**1. Capacità**
Dati: Q = 200 μC, V = 10 V
Formula: C = Q / V
Calcolo: C = 200 μC / 10 V = **20 μF**

**2. Energia**
Dati: C = 100 μF = 100·10⁻⁶ F, V = 20 V
Formula: E = ½ · C · V²
Calcolo: E = ½ · 100·10⁻⁶ · 20² = ½ · 100·10⁻⁶ · 400 = **0,02 J = 20 mJ**

**3. Capacità equivalente in serie**
Dati: 3 condensatori uguali da 30 μF
Formula (caso condensatori uguali): Ceq = C / n
Calcolo: Ceq = 30 μF / 3 = **10 μF**
(In alternativa è corretto anche impostare 1/Ceq = 1/30 + 1/30 + 1/30 = 3/30 → Ceq = 10 μF)

**4. Costante di tempo**
Dati: R = 2 kΩ = 2000 Ω, C = 500 μF = 500·10⁻⁶ F
a) Formula: τ = R · C
Calcolo: τ = 2000 · 500·10⁻⁶ = **1 secondo**
b) Il condensatore si considera praticamente completamente carico dopo **5τ = 5 secondi** (a quel punto ha superato il 99% della carica finale).

---

## Griglia di valutazione riassuntiva

| Parte | Punti max |
|---|---|
| 1 — Vero/Falso | 10 |
| 2 — Scelta multipla | 12 |
| 3 — Domande aperte | 18 |
| 4 — Esercizi numerici | 20 |
| **Totale** | **60** |

Sufficienza: 36/60. Indicativamente:
- 36–42 → 6
- 43–48 → 7
- 49–54 → 8
- 55–60 → 9/10
