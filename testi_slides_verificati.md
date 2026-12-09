# Testi Verificati per le Slide — Frazioni Continue ed Equazioni Diofantee

**Fonte:** C. D. Olds, *Frazioni continue* (Zanichelli, 1968) — Richiami dal **Cap. 1** (*Sviluppo di frazioni*, lezione del 23/11) e svolgimento integrale del **Cap. 2** (*Equazioni diofantee*, pp. 41–62).
**Presentazione PDF generata:** `seminario_frazioni_continue_light.pdf` (versione Light in unico file `pdfLaTeX`, zero immagini, citazioni testuali fedeli di Olds, **38 slide**) e `seminario_frazioni_continue.pdf` (versione completa `XeLaTeX`, font **Nunito + Fira Sans + Fira Math**, con 9 estratti originali ad alta risoluzione di Olds in `estratti_olds/`, **38 slide**), entrambe con animazione passo-passo a 8 slide sulla tabella delle ridotte con le frecce di Olds. Questo file funge da scheletro Markdown di riferimento (pronto anche per eventuale export/injection su Canva).
**Notazione coerente con Olds:** indici a partire da $1$: $[a_1, a_2, \dots, a_n]$, ridotte $c_i = p_i / q_i$ ($i = 1, \dots, n$) con valori iniziali $p_{-1} = 0, p_0 = 1, q_{-1} = 1, q_0 = 0$ e identità fondamentale $p_i q_{i-1} - p_{i-1} q_i = (-1)^i$.
**Verifica numerica:** tutti i passaggi algebrici, le ridotte, le verifiche e il problema dei 5 marinai sono stati ricalcolati e controllati uno per uno in Python.

---

## Slide 1 — Copertina
- **Sopratitolo:** `MATEMATICHE ELEMENTARI DA UN PUNTO DI VISTA SUPERIORE · ARITMETICA`
- **Titolo:** `Frazioni Continue ed Equazioni Diofantee`
- **Sottotitolo:** `Dai metodi elementari di Eulero alla risoluzione generale delle equazioni lineari intere tramite le ridotte delle frazioni continue.`
- **Piè di pagina:** `Relatore: Riccardo Martinelli · Riferimento: C. D. Olds, Frazioni continue (Cap. 2)`

---

## Slide 2 — Il filo del percorso *(già salvata e pulita su Canva)*
- **Titolo:** `Il filo del percorso`
- **6 riquadri:**
  1. **1 · Il problema diofanteo** — Il fattore di Olds ($8x + 5y = 81$) e i limiti dei tentativi ragionati.
  2. **2 · Il metodo di Eulero** — Riduzione dei coefficienti, soluzione in $\mathbb{Z}$, terminazione dell'algoritmo ed esercizio aperto.
  3. **3 · Richiami dal Capitolo 1** — Sviluppo finito, scelta della parità di $n$ e Teorema 1.4 sulle ridotte.
  4. **4 · Il caso base $ax - by = \pm 1$** — Dalla penultima ridotta alla soluzione particolare e generale.
  5. **5 · Il caso generale $Ax \pm By = \pm C$** — Condizione del M.C.D. e procedura completa per tutti i casi.
  6. **6 · I cinque marinai e sintesi** — Il rompicapo delle noci di cocco e il confronto fra i tre metodi.

---

## Slide 3 — Che cos'è un'equazione diofantea? (Olds §2.1)
- **Titolo:** `Equazioni diofantee: il problema del fattore`
- **Testo 1:** Un fattore compra mucche a $80\,000$ lire l'una e maiali a $50\,000$ lire l'uno, spendendo in tutto $810\,000$ lire. Indicando con $x$ il numero delle mucche e con $y$ quello dei maiali si ottiene l'equazione lineare:
- **Box formula:** `80 000x + 50 000y = 810 000   ⇔   8x + 5y = 81`
- **Testo 2:** Senza restrizioni, $8x + 5y = 81$ è un'equazione *indeterminata*: scegliendo qualunque valore reale (ad esempio $x = 1/2$) si ricava subito $y = 77/5$. Imponendo però che $x$ e $y$ siano **interi** (e qui anche non negativi), entriamo nel campo delle *equazioni diofantee*, così chiamate in onore di Diofanto di Alessandria (III sec. d.C.).

---

## Slide 4 — Primo approccio: i tentativi ragionati (Olds §2.1)
- **Titolo:** `Primo approccio: i tentativi ragionati`
- **Testo 1:** Scrivendo l'equazione nella forma $81 - 8x = 5y$, ci basta cercare gli interi non negativi $x$ tali che $81 - 8x$ sia un multiplo non negativo di $5$. Poiché $8x \le 81$, i candidati possibili sono soltanto $x = 0, 1, 2, \dots, 10$.
- **Box formula:** `x = 2  ⇒  81 − 16 = 65 = 5·13  ⇒  (2, 13)    •    x = 7  ⇒  81 − 56 = 25 = 5·5  ⇒  (7, 5)`
- **Testo 2:** Il fattore può quindi aver comprato $2$ mucche e $13$ maiali, oppure $7$ mucche e $5$ maiali. Procedere per tentativi ragionati è utile ed efficace con coefficienti piccoli, ma non fornisce un metodo sistematico e diventa impraticabile non appena i numeri crescono.

---

## Slide 5 — Il metodo di Eulero: idea e prima riduzione (Olds §2.2)
- **Titolo:** `Il metodo di Eulero: idea e prima riduzione`
- **Testo 1:** Nel suo celebre trattato *Algebra* (1770), Eulero risolve $8x + 5y = 81$ riducendo progressivamente i coefficienti. Si isola anzitutto la variabile con il **coefficiente minore** ($y$) e si mettono in evidenza i massimi multipli di $5$ contenuti in $81$ ($5\cdot 16 + 1$) e in $8$ ($5\cdot 1 + 3$):
- **Box formula:** `y = (81 − 8x)/5 = (16 − x) + (1 − 3x)/5 = (16 − x) + t    con  t = (1 − 3x)/5  ⇔  3x + 5t = 1`
- **Testo 2:** Poiché sia $x$ sia $y$ devono essere interi, anche la frazione $t = (1 - 3x)/5$ deve essere un numero intero. Il problema originario si è così ridotto a trovare le soluzioni intere $(x, t)$ della nuova equazione $3x + 5t = 1$, a coefficienti più piccoli.

---

## Slide 6 — Il metodo di Eulero: seconda riduzione e soluzione generale (Olds §2.2)
- **Titolo:** `Metodo di Eulero: seconda riduzione e soluzione`
- **Testo 1:** Applichiamo lo stesso schema a $3x + 5t = 1$, isolando la variabile col coefficiente minore ($x$) e scrivendo $5 = 2\cdot 3 - 1$: otteniamo $x = (1 - 5t)/3 = -2t + (t + 1)/3 = -2t + u$, dove l'intero $u = (t + 1)/3$ fissa subito $t = 3u - 1$.
- **Box formula:** `x = −2(3u − 1) + u = 2 − 5u    •    y = 16 − (2 − 5u) + (3u − 1) = 13 + 8u    (u ∈ ℤ)`
- **Testo 2:** Risalendo per sostituzione a ritroso, ogni intero $u = 0, \pm 1, \pm 2, \dots$ produce una soluzione intera. La verifica diretta conferma l'identità per ogni $u$: $8(2 - 5u) + 5(13 + 8u) = 16 - 40u + 65 + 40u = 81$.

---

## Slide 7 — Dalla soluzione generale alle soluzioni non negative (Olds §2.2)
- **Titolo:** `Dalla soluzione generale alle soluzioni non negative`
- **Testo 1:** Al variare del parametro $u \in \mathbb{Z}$ l'equazione ha infinite soluzioni intere: ad esempio per $u = -2, -1, 0, 1, 2$ si ottengono $(12, -3)$, $(7, 5)$, $(2, 13)$, $(-3, 21)$, $(-8, 29)$, ossia tutti i punti a coordinate intere sulla retta $8x + 5y = 81$.
- **Box formula:** `2 − 5u ≥ 0  e  13 + 8u ≥ 0   ⇔   −13/8 ≤ u ≤ 2/5   ⇒   u ∈ {−1, 0}`
- **Testo 2:** Imponendo i vincoli del problema ($x \ge 0$ e $y \ge 0$), l'intero $u$ deve cadere tra $-1{,}625$ e $0{,}4$. Gli unici valori ammissibili sono $u = -1 \to (7, 5)$ e $u = 0 \to (2, 13)$: la parametrizzazione separa nettamente il calcolo di tutte le soluzioni intere dal filtraggio dei vincoli.

---

## Slide 8 — Osservazioni critiche sul metodo di Eulero (Olds §2.2, p. 45)
- **Titolo:** `Osservazioni critiche sul metodo di Eulero`
- **Estratto originale Olds:** `estratti_olds/olds_2_2_osservazioni.png` (p. 45)
- **Testo 1:** Con $8 = 5\cdot 2 - 2$ si ha $y = (16 - 2x) + \frac{1+2x}{5}$ e si giunge più in fretta alla stessa famiglia ($x = 2 + 5u$, $y = 13 - 8u$).
- **Box formula:** `6x + 15y = 17  ⇒  x = (2 − 2y) + (5 − 3y)/6  ⇒  3(2t + y) = 5  (impossibile!)`
- **Testo 2:** Su un'equazione priva di soluzioni come $6x + 15y = 17$ (il primo membro è divisibile per $3$, mentre $17$ non lo è), il metodo di Eulero conduce inevitabilmente a una contraddizione intera.

---

## Slide 9 — Quando termina il metodo di Eulero?
- **Titolo:** `Quando termina il metodo di Eulero?`
- **Testo 1:** Isolando sempre il coefficiente minore $b < a$, si sostituisce $(a, b)$ con $(b, r)$ dove $0 \le r < b$ (o $|r| \le b/2 < b$ con resti negativi): la successione $|a| > |b| > |r_1| > |r_2| > \dots \ge 0$ è strettamente decrescente in $\mathbb{N}$ (la stessa discesa dell'algoritmo di Euclide). Per il **principio del buon ordinamento**, l'algoritmo termina sempre in un numero finito di passi.
- **Esito 1 (coefficiente $1$):** Se $(a, b) = 1$ (o se $d = (a, b)$ divide anche il termine noto), il denominatore scompare, si ottiene un parametro intero libero $u \in \mathbb{Z}$ e infinite soluzioni.
- **Esito 2 (divisore $d > 1$ incompatibile):** Se $d = (a, b) > 1$ non divide $c$, ci si arresta su una contraddizione intera (es. $3(2t + y) = 5$) e non esistono soluzioni intere.

---

## Slide 10 — Esempio aperto: il problema dei due resti (Olds §2.2, Es. 7, p. 46)
- **Titolo:** `Esempio aperto: il problema dei due resti`
- **Estratto originale Olds:** `estratti_olds/olds_2_2_problema7.png` (p. 46, Problemi 2.2, n. 7)
- **Impostazione:** $N = 20x + 2$ e $N = 30y + 12$ ($x, y \in \mathbb{Z}$) $\implies 20x - 30y = 10$.
- **Punti da esplorare insieme:** ruolo del fattore comune tra $20$, $30$ e $10$; esecuzione di Eulero con o senza divisione preventiva per $10$; ricerca del minimo $N > 0$ e della famiglia completa.

---

## Slide 11 — Svolgimento: 20x − 30y = 10 e la famiglia di N
- **Titolo:** `Svolgimento: 20x − 30y = 10 e la famiglia di N`
- **Riduzione e passo di Eulero:** $d = (20, 30) = 10 \mid 10 \implies 2x - 3y = 1$. Isolando $x$: $x = \frac{1 + 3y}{2} = y + \frac{1 + y}{2} = y + u \implies y = 2u - 1$, $x = 3u - 1$ ($u \in \mathbb{Z}$).
- **Senza dividere prima per $10$:** $x = \frac{10 + 30y}{20} = y + \frac{10 + 10y}{20} = y + u \implies 10(2u - y) = 10$, il fattore $10$ si semplifica comunque!
- **Ricostruzione di $N$:** $N = 20(3u - 1) + 2 = 60u - 18$ (passo $60 = \operatorname{mcm}(20, 30)$). Minimo positivo ($u = 1$): **$N = 42$** ($42 = 20\cdot 2 + 2 = 30\cdot 1 + 12$); $u = 2 \implies N = 102$; in generale $N = 42 + 60k$ ($k \in \mathbb{Z}$).

---

## Slide 12 — Richiamo dal Capitolo 1: sviluppo finito e parità (Olds Teoremi 1.1–1.2)
- **Titolo:** `Richiamo dal Capitolo 1: sviluppo finito e parità`
- **Testo 1:** Per costruire un metodo completamente sistematico riprendiamo i risultati sulle frazioni continue aritmetiche limitate. Per il **Teorema 1.1**, ogni numero razionale $a/b$ si esprime come frazione continua finita $[a_1, a_2, \dots, a_n]$ applicando l'algoritmo euclideo delle divisioni successive.
- **Box formula:** `a/b = [a₁, a₂, …, aₙ] = [a₁, …, aₙ − 1, 1]  (se aₙ > 1)   •   [a₁, …, aₙ₋₁, 1] = [a₁, …, aₙ₋₁ + 1]`
- **Testo 2:** Per il **Teorema 1.2**, l'ultimo quoziente parziale $a_n$ può sempre essere modificato in modo che il numero $n$ dei termini dello sviluppo sia, a nostra scelta, **pari** oppure **dispari**. Questa libertà sarà decisiva per controllare il segno nell'equazione diofantea.

---

## Slide 13 — Richiamo dal Capitolo 1: le ridotte e il Teorema 1.4 (Olds Teoremi 1.3–1.5)
- **Titolo:** `Richiamo dal Capitolo 1: le ridotte e il Teorema 1.4`
- **Testo 1:** Troncando $[a_1, \dots, a_n]$ al passo $i$ si ottengono le ridotte $c_i = p_i / q_i$ (con $c_n = a/b$). Per il **Teorema 1.3**, esse si calcolano in tabella tramite le ricorrenze $p_i = a_i p_{i-1} + p_{i-2}$ e $q_i = a_i q_{i-1} + q_{i-2}$, partendo da $p_{-1}=0, p_0=1$ e $q_{-1}=1, q_0=0$.
- **Box formula:** `Teorema 1.4:   pᵢ·qᵢ₋₁ − pᵢ₋₁·qᵢ = (−1)ⁱ    per ogni i ≥ 0`
- **Testo 2:** Dal **Corollario 1.5** segue che ogni ridotta $p_i/q_i$ ($i \ge 1$) è sempre ridotta ai minimi termini, perché ogni divisore comune di $p_i$ e $q_i$ deve dividere $(-1)^i$, ossia può essere solo $\pm 1$. Questa identità è il motore del metodo risolutivo.

---

## Slide 14 — Il caso base: l'equazione ax − by = 1 (Olds §2.3, Teorema 2.1)
- **Titolo:** `Il caso base: l'equazione ax − by = 1 (Teorema 2.1)`
- **Testo 1:** Avviciniamoci al caso generale per gradi, iniziando dall'equazione $ax - by = 1$ con $a$ e $b$ interi positivi. Osservazione preliminare: $a$ e $b$ non possono avere divisori comuni maggiori di $1$, altrimenti tale divisore dividerebbe il primo membro e quindi $1$; è pertanto necessario che $(a, b) = 1$.
- **Box formula:** `a/b = [a₁, a₂, …, aₙ]   ⇒   cₙ₋₁ = pₙ₋₁/qₙ₋₁,   cₙ = pₙ/qₙ = a/b   ⇒   pₙ = a,  qₙ = b`
- **Testo 2:** Sviluppiamo $a/b$ in frazione continua limitata e consideriamo le ultime due ridotte $c_{n-1}$ e $c_n$. Poiché sia $a/b$ sia $p_n/q_n$ sono frazioni ai minimi termini con denominatori positivi, si conclude necessariamente che $p_n = a$ e $q_n = b$.

---

## Slide 15 — La penultima ridotta fornisce la soluzione particolare (Olds §2.3)
- **Titolo:** `La penultima ridotta fornisce la soluzione particolare`
- **Testo 1:** Sostituendo $p_n = a$ e $q_n = b$ nel Teorema 1.4 ($p_n q_{n-1} - q_n p_{n-1} = (-1)^n$) otteniamo immediatamente la relazione fondamentale che lega $a$ e $b$ alla penultima ridotta $c_{n-1} = p_{n-1}/q_{n-1}$:
- **Box formula:** `a·qₙ₋₁ − b·pₙ₋₁ = (−1)ⁿ    ⇒    con n PARI:  a·qₙ₋₁ − b·pₙ₋₁ = 1   ⇒   (x₀, y₀) = (qₙ₋₁, pₙ₋₁)`
- **Testo 2:** Se il numero $n$ di quozienti parziali è **pari**, $(-1)^n = +1$ e il confronto con $ax - by = 1$ consegna subito la soluzione particolare $(x_0, y_0) = (q_{n-1}, p_{n-1})$. Se invece lo sviluppo iniziale ha $n$ dispari, applichiamo il Teorema 1.2 sull'ultimo termine per renderlo pari e ricalcoliamo la penultima ridotta.

---

## Slide 16 — Dalla soluzione particolare alla soluzione generale (Olds §2.3)
- **Titolo:** `Dalla soluzione particolare alla soluzione generale`
- **Testo 1:** Nota una soluzione particolare $(x_0, y_0)$ di $ax - by = 1$, sia $(x, y)$ una qualsiasi altra soluzione intera. Sottraendo $ax_0 - by_0 = 1$ da $ax - by = 1$ si ricava $a(x - x_0) = b(y - y_0)$. Poiché $b$ divide il primo membro e $(a, b) = 1$, $b$ deve dividere $(x - x_0)$.
- **Box formula:** `x − x₀ = tb  ⇒  x = x₀ + tb    •    a(tb) = b(y − y₀)  ⇒  y = y₀ + ta    (t = 0, ±1, ±2, …)`
- **Testo 2:** Viceversa, sostituendo qualunque intero $t$ nell'equazione si verifica direttamente: $a(x_0 + tb) - b(y_0 + ta) = (ax_0 - by_0) + tab - tab = 1$. La coppia $(x_0, y_0)$ fissa un punto iniziale e il parametro $t$ descrive tutte e sole le infinite soluzioni intere.

---

## Slide 17–24 — Esempio svolto: 205x − 93y = 1 (Olds §2.3, Esempio 1 — sequenza progressiva in 8 slide)
- **Titolo:** `Esempio svolto: 205x − 93y = 1`
- **Introduzione comune:** Poiché $205 = 5\cdot 41$ e $93 = 3\cdot 31$, $(205, 93) = 1$. Lo sviluppo naturale $205/93 = [2, 4, 1, 8, 2]$ ha $n = 5$ (dispari); lo riscriviamo con $n = 6$ (pari) come $[2, 4, 1, 8, 1, 1]$.
- **Progressione della tabella delle ridotte (con frecce di Olds, Cap. 1, Tabella 1, p. 33):**
  - **Slide 17 (Passo 0):** impostazione della tabella con i quozienti $a_1,\dots,a_6$ e i valori iniziali $(p_{-1},p_0)=(0,1)$, $(q_{-1},q_0)=(1,0)$.
  - **Slide 18 (Passo $i=1$):** $p_1 = 2\cdot 1 + 0 = 2$, $q_1 = 2\cdot 0 + 1 = 1$, $c_1 = 2/1$.
  - **Slide 19 (Passo $i=2$):** $p_2 = 4\cdot 2 + 1 = 9$, $q_2 = 4\cdot 1 + 0 = 4$, $c_2 = 9/4$.
  - **Slide 20 (Passo $i=3$):** $p_3 = 1\cdot 9 + 2 = 11$, $q_3 = 1\cdot 4 + 1 = 5$, $c_3 = 11/5$.
  - **Slide 21 (Passo $i=4$):** $p_4 = 8\cdot 11 + 9 = 97$, $q_4 = 8\cdot 5 + 4 = 44$, $c_4 = 97/44$.
  - **Slide 22 (Passo $i=5$, penultima ridotta):** $p_5 = 1\cdot 97 + 11 = 108 = y_0$, $q_5 = 1\cdot 44 + 5 = 49 = x_0$, $c_5 = 108/49$.
  - **Slide 23 (Passo $i=6$, verifica finale):** $p_6 = 1\cdot 108 + 97 = 205$, $q_6 = 1\cdot 49 + 44 = 93$, $c_6 = 205/93$.
  - **Slide 24 (Soluzione generale e verifica):** tabella completa con colonna $i=5$ evidenziata; $x = 49 + 93t$, $y = 108 + 205t$ ($t \in \mathbb{Z}$); verifica per $t = 0$ ($205\cdot 49 - 93\cdot 108 = 1$) e $t = 1$ ($205\cdot 142 - 93\cdot 313 = 1$).

---

## Slide 25 — L'equazione ax − by = −1: Modo 1 (sviluppo dispari, Olds §2.3, Es. 2)
- **Titolo:** `L'equazione ax − by = −1: Modo 1 (sviluppo dispari)`
- **Testo:** Per risolvere $ax - by = -1$ con $(a, b) = 1$ (esempio: $205x - 93y = -1$), sviluppiamo $a/b$ con un numero **dispari** $n$ di quozienti parziali: $205/93 = [2, 4, 1, 8, 2]$ ($n = 5$), così $(-1)^5 = -1$. La penultima ridotta $c_4 = 97/44$ fornisce $(x_0, y_0) = (44, 97)$, da cui $x = 44 + 93t$, $y = 97 + 205t$ ($t \in \mathbb{Z}$). Verifica per $t = 0$: $9020 - 9021 = -1$; per $t = -1$: $(-49, -108) \implies -10\,045 + 10\,044 = -1$.

---

## Slide 26 — L'equazione ax − by = −1: Modo 2 (complemento, Olds §2.3, Es. 3)
- **Titolo:** `L'equazione ax − by = −1: Modo 2 (complemento)`
- **Testo:** Nota già una soluzione particolare $(x_0, y_0) = (49, 108)$ di $ax - by = +1$, si pone $x_1 = b - x_0$ e $y_1 = a - y_0$, così $ax_1 - by_1 = -(ax_0 - by_0) = -1$. Qui $x_1 = 93 - 49 = 44$ e $y_1 = 205 - 108 = 97$: stessa soluzione generale $x = 44 + 93t$, $y = 97 + 205t$ del Modo 1.

---

## Slide 27 — L'equazione ax − by = −1: Modo 3 (cambio di segno, Olds §2.3, Es. 4)
- **Titolo:** `L'equazione ax − by = −1: Modo 3 (cambio di segno)`
- **Testo:** Moltiplicando $205(49) - 93(108) = +1$ per $-1$ si trova subito $(x_1, y_1) = (-49, -108)$, da cui $x = -49 + 93t$, $y = -108 + 205t$. Le parametrizzazioni dei Modi 1–2 e del Modo 3 generano esattamente le stesse coppie, sfalsate di un'unità sull'indice $t$ (es. $t = 2$ nella prima e $t = 3$ nella seconda danno entrambe $(230, 507)$).

---

## Slide 28 — Estensione: l'equazione ax − by = c con (a, b) = 1 (Olds §2.4)
- **Titolo:** `Estensione: l'equazione ax − by = c con (a, b) = 1`
- **Testo 1:** Una volta trovata una soluzione particolare $(x_0, y_0) = (q_{n-1}, p_{n-1})$ di $ax - by = 1$, il passaggio a un qualunque termine noto intero $c$ (positivo o negativo) è immediato: moltiplicando $ax_0 - by_0 = 1$ per $c$ si ha $a(cx_0) - b(cy_0) = c$, dunque $(cx_0, cy_0)$ è soluzione particolare di $ax - by = c$.
- **Box formula:** `x = c·qₙ₋₁ + bt    •    y = c·pₙ₋₁ + at    (t = 0, ±1, ±2, …)`
- **Testo 2:** Su $205x - 93y = 5$, moltiplicando $(49, 108)$ per $5$ si ottiene $(245, 540)$, cioè $x = 245 + 93t$, $y = 540 + 205t$ (per $t=1$: $205\cdot 338 - 93\cdot 745 = 69\,290 - 69\,285 = 5$). Analogamente, per $205x - 93y = -5$ si ottiene $x = -245 + 93t$, $y = -540 + 205t$ (per $t=2$: $(-59, -130)$ dà $-5$).

---

## Slide 29 — Estensione: l'equazione ax + by = c con (a, b) = 1 (Olds §2.5)
- **Titolo:** `Estensione: l'equazione ax + by = c con (a, b) = 1`
- **Testo 1:** Per l'equazione con il segno più ($a, b > 0$, $(a, b) = 1$), sviluppiamo ancora $a/b$ con $n$ pari per avere $aq_{n-1} - bp_{n-1} = 1$. L'artificio di Olds consiste nello scrivere $ax + by = c\cdot 1 = c(aq_{n-1} - bp_{n-1})$ e raggruppare: $a(cq_{n-1} - x) = b(y + cp_{n-1})$.
- **Box formula:** `x = c·qₙ₋₁ − tb    •    y = ta − c·pₙ₋₁    (t = 0, ±1, ±2, …)`
- **Testo 2:** Poiché $(a, b) = 1$, $b$ divide $(cq_{n-1} - x)$, quindi esiste $t \in \mathbb{Z}$ tale che $cq_{n-1} - x = tb$, ossia $x = cq_{n-1} - tb$; sostituendo segue $a(tb) = b(y + cp_{n-1})$, da cui $y = ta - cp_{n-1}$. La verifica diretta conferma che i termini $-tab + tab$ si elidono lasciando $c$.

---

## Slide 30 — Esempio svolto: 13x + 17y = ±300 (Olds §2.5, Esempi 1–2)
- **Titolo:** `Esempio svolto: 13x + 17y = 300 e 13x + 17y = −300`
- **Testo 1:** Sviluppiamo $13/17 = [0, 1, 3, 4]$ ($n = 4$, pari): le ridotte sono $0/1, 1/1, 3/4, 13/17$, quindi $(x_0, y_0) = (4, 3)$ soddisfa $13(4) - 17(3) = 1$. Scriviamo $13x + 17y = 300(13\cdot 4 - 17\cdot 3)$, che riordinata diventa $13(x - 1200) = -17(y + 900)$.
- **Box formula:** `13x + 17y = 300  ⇒  x = 1200 + 17t,  y = −900 − 13t   •   per −300:  x = −1200 + 17t,  y = 900 − 13t`
- **Testo 2:** Poiché $(13, 17) = 1$, $17$ divide $(x - 1200)$, quindi $x = 1200 + 17t$ e, sostituendo, $y = -900 - 13t$ (nota: per $t = -70$ emerge l'unica soluzione positiva $(10, 10)$). Per $-300$ lo stesso procedimento dà $13(x + 1200) = -17(y - 900)$, quindi $x = -1200 + 17t$, $y = 900 - 13t$.

---

## Slide 31 — Il caso generale Ax ± By = ±C: risolubilità (Olds §2.6)
- **Titolo:** `Il caso generale Ax ± By = ±C e la condizione di risolubilità`
- **Testo 1:** Moltiplicando eventualmente per $-1$, ogni equazione lineare $\pm Ax \pm By = C$ si riduce a $Ax + By = \pm C$ oppure $Ax - By = \pm C$ con $A, B > 0$. Sia $d = (A, B)$: se $d$ **non divide** $C$, non esistono soluzioni intere, perché il primo membro è divisibile per $d$ mentre $C$ non lo è.
- **Box formula:** `Ax ± By = ±C è risolubile in ℤ   ⇔   d = (A, B) divide C`
- **Testo 2:** Se invece $d \mid C$, dividiamo $A, B, C$ per $d$ ottenendo $ax \pm by = c$ con $(a, b) = 1$, che ha le stesse identiche soluzioni. Esempio di Olds: in $410x - 186y = 10$ si ha $d = (410, 186) = 2 \mid 10$; dividendo per $2$ si torna a $205x - 93y = 5$, cioè $x = 245 + 93t$, $y = 540 + 205t$.

---

## Slide 32 — Sommario: la procedura completa (Olds §2.6, p. 58–59)
- **Titolo:** `Sommario: la procedura completa per Ax ± By = ±C`
- **4 passi puliti:**
  1. `1 · Calcola d = (A, B)` — Verifica se $d \mid C$; in caso negativo non esistono soluzioni intere.
  2. `2 · Riduci per d` — Dividi $A, B, C$ per $d$ ottenendo $ax + by = c$ oppure $ax - by = c$ con $(a, b) = 1$.
  3. `3 · Sviluppa a/b con n pari` — Calcola la tabella delle ridotte e leggi la penultima ridotta $p_{n-1}/q_{n-1}$.
  4. `4 · Scrivi la famiglia in t ∈ ℤ` — Applica la formula corrispondente al segno dell'equazione.
- **Box formule finali:** `ax + by = c:  x = c·qₙ₋₁ − tb,  y = ta − c·pₙ₋₁    •    ax − by = c:  x = c·qₙ₋₁ + tb,  y = c·pₙ₋₁ + ta`

---

## Slide 33 — Un problema celebre: marinai, noci di cocco e scimmie (Olds §2.7)
- **Titolo:** `Un problema celebre: marinai, noci di cocco e scimmie`
- **Testo 1:** Cinque marinai naufragano su un'isola e raccolgono un mucchio di $x$ noci di cocco. Nella notte il primo si sveglia, divide le noci in $5$ mucchi uguali, vede che ne avanza $1$ (che getta alle scimmie), nasconde la sua parte e torna a dormire. A turno, gli altri quattro fanno esattamente lo stesso, sempre con resto $1$ per le scimmie.
- **Box evidenza:** `5 divisioni notturne (ogni volta resto 1 alle scimmie)  →  al mattino divisione in 5 parti ESATTE (resto 0!)`
- **Testo 2:** La mattina dopo, con l'aria più innocente del mondo, i cinque marinai dividono le noci rimaste in $5$ mucchi uguali e **questa volta non ne avanza nessuna**. Il problema (reso celebre anche da Martin Gardner su *Scientific American*, 1958) chiede il minimo numero originario $x$ di noci.

---

## Slide 34 — Tradurre i cinque marinai in un'equazione diofantea (Olds §2.7)
- **Titolo:** `Tradurre i cinque marinai in un'equazione diofantea`
- **Testo 1:** Sia $x$ il numero iniziale di noci. Il primo marinaio prende $(x - 1)/5$ e lascia $\frac{4(x - 1)}{5}$. Il secondo prende $\frac{1}{5}\!\left[\frac{4}{5}(x - 1) - 1\right] = \frac{4x - 9}{25}$ e ne lascia quattro volte tanto, ossia $\frac{16x - 36}{25}$.
- **Box formula:** `Dopo 3°, 4° e 5° marinaio:  (64x−244)/125  →  (256x−1476)/625  →  (1024x−8404)/3125 = 5y`
- **Testo 2:** Poiché al mattino l'ultimo mucchio si divide esattamente per $5$ dando $y$ noci a ciascun marinaio (con $y$ intero), moltiplicando entrambi i membri per $3125$ otteniamo l'equazione diofantea lineare: **$1024x - 15\,625y = 8404$**.

---

## Slide 35 — Le frazioni continue su 1024x − 15 625y = 8404 (Olds §2.7)
- **Titolo:** `Le frazioni continue domano 1024x − 15 625y = 8404`
- **Testo 1:** Scomponendo in fattori primi vediamo subito che $1024 = 2^{10}$ e $15\,625 = 5^6$, quindi $(1024, 15\,625) = 1$ e l'equazione ammette infinite soluzioni. Cerchiamo una soluzione particolare $(x_1, y_1)$ di $1024x - 15\,625y = 1$ sviluppando $1024/15\,625$ con $n = 10$ (pari):
- **Box tabella ridotte:** `1024/15 625 = [0, 15, 3, 1, 6, 2, 1, 3, 2, 1]  ⇒  p₉/q₉ = 711 / 10 849  ⇒  (x₁, y₁) = (10 849, 711)`
- **Testo 2:** In sole dieci colonne di tabella (con ridotte $p_i$: $0, 1, 3, 4, 27, 58, 85, 313, \mathbf{711}, 1024$ e $q_i$: $1, 15, 46, 61, 412, 885, 1297, 4776, \mathbf{10\,849}, 15\,625$) otteniamo $1024(10\,849) - 15\,625(711) = 1$, senza alcun tentativo empirico.

---

## Slide 36 — Il risultato minimo: 3121 noci di cocco (Olds §2.7)
- **Titolo:** `Il risultato minimo: 3121 noci di cocco`
- **Testo 1:** Moltiplicando $(10\,849, 711)$ per $c = 8404$ troviamo $x_0 = 91\,174\,996$ e $y_0 = 5\,975\,244$, da cui la soluzione generale $x = 91\,174\,996 + 15\,625t$ e $y = 5\,975\,244 + 1024t$ ($t \in \mathbb{Z}$). Per avere $x > 0$ e $y > 0$ servono $t > -5835{,}1997\dots$ e $t > -5835{,}1992\dots$.
- **Box formula:** `t minimo = −5835   ⇒   x = 91 174 996 − 91 171 875 = 3121    •    y = 5 975 244 − 5 975 040 = 204`
- **Testo 2:** Il numero minimo di noci era **$3121$** e al mattino ciascuno riceve **$204$** noci. Verifica completa: nei $5$ turni notturni restano $2496 \to 1996 \to 1596 \to 1276 \to 1020$ noci (ogni volta con resto $1$ alle scimmie), e al mattino $1020 = 5 \cdot 204$ con **resto $0$**!

---

## Slide 37 — Uno sguardo d'insieme: tre metodi, una stessa struttura
- **Titolo:** `Tre metodi, una stessa struttura`
- **3 riquadri di confronto:**
  - **Tentativi ragionati:** intuitivi sui numeri piccoli, allenano il senso numerico ma non offrono un metodo generale.
  - **Metodo di Eulero:** trasparente algebricamente nella discesa sui coefficienti e nell'introduzione del parametro intero.
  - **Frazioni continue:** sistematico, tabellare e potente, capace di domare coefficienti enormi in pochi passaggi.
- **Conclusione:** Da un punto di vista superiore, sotto tutti e tre gli approcci agisce la stessa struttura aritmetica: l'**algoritmo di Euclide** produce una combinazione lineare di Bézout tramite le ridotte, una soluzione particolare fissa il punto di partenza e il parametro intero $t$ genera l'intera famiglia.

---

## Slide 38 — Chiusura
- **Testo:** `Grazie per l'attenzione!`
