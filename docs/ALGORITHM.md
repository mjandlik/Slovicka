# Slovíčka – Specifikace algoritmu učení („míra naučení")

> **Stav:** algoritmus v0.2 **zapojen do aplikace** od `index.html` v95 (aktuální app: v106).
> Starý count‑based plánovač nahrazen; při prvním načtení proběhne jednorázová migrace
> stávajícího stavu (§11).
> **Verze spec:** 0.2 (27. 6. 2026). Aktualizuje se podle nových požadavků (viz Changelog).
>
> Související: [`TESTING.md`](TESTING.md) (regresní testy tohoto algoritmu);
> [`ARCHITECTURE.md`](ARCHITECTURE.md) (stavba aplikace).

---

## 1. Filozofie

Plánovač řídí **kdy se každé slovíčko vrátí**, na základě jediné veličiny
**`m` = míra naučení = interval do dalšího návratu, v sekundách**.

- *Vím / Nevím* jsou jen **okamžitý signál** v daný moment. Neplánují – jen upraví `m`.
- Teprve `m` (a uplynulý čas) rozhoduje o návratu.
- **Sekundy** jsou nutné, protože učení jede rychle: ~2 s na slovo, které umím. Stejná škála
  pak plynule pokrývá sekundy (čerstvý dril) → minuty → hodiny → dny → měsíce.

---

## 2. Datový model

Jednotka plánování je **karta = (slovo × směr)**. Každé slovo má **dva nezávislé směry**:
- `cs` – do češtiny,
- `fw` – do cizího jazyka.

Stav každé karty:

| Pole | Typ | Význam |
|---|---|---|
| `m` | sekundy | míra naučení (interval). 0 = ještě neviděno |
| `lastReviewed` | čas | kdy bylo naposledy zobrazeno |
| `dueAt` | čas | `lastReviewed + m·K` – kdy je zase „po termínu" |
| `seen` | bool | bylo už někdy zobrazeno |
| `retired` | bool | „Naučeno" (mimo plán) |
| `buriedUntil` | čas | schováno do tohoto okamžiku (sourozenec) |
| `added` | čas | kdy bylo slovo přidáno (pro pořadí nových) |

Pozn.: stará „síla" (strength 0–4) se používá jen jednorázově při **migraci** (§11).

Pozn. (app v109): **AI věty** plánovač nemění. Vybraná karta se jen může zobrazit jako věta
místo slovíčka; hodnocení jde do stejné karty. Podrobně [`SENTENCES.md`](SENTENCES.md) §6.

---

## 3. Jádro: míra naučení a retrievabilita

- **Termín:** `dueAt = lastReviewed + m · K`, kde `K` je faktor cílové retence (§9).
  Karta je **po termínu (dozrálá)**, když `now ≥ dueAt`.
- **Retrievabilita** (odhad „jak si to teď pamatuju"):
  ```
  R = 0.9 ^ (elapsed / m),   elapsed = now − lastReviewed
  ```
  Při termínu je R blízko cílové retence; čím víc po termínu, tím nižší R.

---

## 4. Hodnocení (Vím / Nevím) – jak se mění `m`

Dvě tlačítka stačí; jsou to přesně binární signály, které tato míra potřebuje.

### 4.1 Nové slovo (poprvé)
- **Vím:** `m ← INIT_M` (30 s).
- **Nevím:** `m ← MIN_M` (10 s).
- `seen ← true`.

### 4.2 Vím u dozrálého slova (`now ≥ dueAt`)
```
m ← m · ( G_MIN + (G_MAX − G_MIN) · (1 − R) )
```
- `G_MIN=2.0`, `G_MAX=4.0`.
- **Čím nižší R (čím déle bez opakování), tím větší skok** – vybavení skoro zapomenutého
  slova posílí stopu víc. (R≈0.9 → ×~2.2; R≈0.0 → ×~4.0.)

### 4.3 Vím předčasně (`now < dueAt`)
- **Bez růstu** `m` (anti‑inflace) – „vím to teď" hned po zobrazení nic nedokazuje.
- Výjimka: **cram režim** (§10.3) růst povolí vědomě.

### 4.4 Nevím (na již viděném slově)
```
m ← clamp( m · LAPSE, MIN_M, RELEARN )   LAPSE = 0.35, RELEARN = 30 s
```
- Měkký propad **se stropem `RELEARN`**: malá `m` klesnou úměrně (×0,35), velká `m`
  (slovo už v opakovací fázi) spadnou na strop ~30 s. **Bez stropu** by silné slovo po Nevím
  skončilo za minuty až hodiny a v session by se nevrátilo (vada opravená v app v96).
- Tím se propadlé slovo vždy vrátí v řádu sekund až ~minuty k dotažení ještě v session.

### 4.5 Po každém hodnocení
- `lastReviewed ← now`, `dueAt ← now + m·K`.
- Pokud `m ≥ M_CAP` (360 dní) → `retired ← true` (Naučeno).

---

## 5. Dvě fronty (klíčové)

Karty se podle `m` dělí na dvě **oddělené** fronty. **Nikdy se nemíchají do jednoho řazení** –
jinak krátkodobý dril uvázne za denním backlogem a vše spadne (viz past v testu).

| Fronta | Podmínka | Řazení při výběru |
|---|---|---|
| **Učení** | `m < GRAD` (1 den) | **nejmenší `m` první** (aktivně dřená / čerstvě propadlá); tie-break nejbližší `dueAt` |
| **Opakování** | `m ≥ GRAD` | nejvíc opožděné = **nejnižší R** první |

Přechod karty z učení do opakování (`m` překročí 1 den) = **graduace**.

---

## 6. Pracovní sada a přísun nových slov

Přísun nových **není „za den" ani „za session"** (délka session se dopředu nezná).
Jednotka je **pracovní sada** = kolik slov držet v aktivním drilu naráz.

- **Aktivní dril** = slova s `m < LEARN_ACTIVE` (10 min). To jsou ta, co teď reálně dřeš.
- Nové slovo se zavede, **jen když je v aktivním drilu méně než `WORKSET` slov**.
- Jak slovo z aktivního drilu „vyleze" (jeho `m` přeroste 10 min), uvolní místo dalšímu.

Důsledky (ověřené testem):
- Pool se drží na ~`WORKSET` **bez ohledu na délku session** – nikdy nepřeteče.
- Počet nových **škáluje s tím, kolik se reálně učím**, ne s kalendářem.
- Při backlogu (po mezeře, migrace) je pool plný stávajících slov → **nová se sama
  pozastaví**, dokud nedoženu opakování. Nesype nová na hromadu.
- `WORKSET` = uživatelský posuvník **„Pestrost rotace"** (default ~8–10).

### 6.1 Garantovaný přítok (trickle) – nutné na velké sadě
Sama brána „aktivních < `WORKSET`" na velké sadě **nestačí**: kvůli migraci a propadům po
Nevím je aktivní pool **trvale ≥ `WORKSET`**, takže by se nově přidaná slova na pozadí
**nikdy nezavedla** (ověřeno testem: 0/50). Proto navíc platí **garantovaný pomalý přítok**:

- I když je pool plný, zaveď **1 nové slovo na každých `TRICKLE` (≈25) probraných karet**.
- Přítok se „nastartuje" až **po prvních ~8 kartách session**, aby po mezeře platilo
  „opakování po termínu první" (úvod session není zaplaven novými).

Tím se nová slova **nikdy zcela neudusí** ani na zaneprázdněné sadě, a zároveň **nezaplaví**
(rychlost je svázaná s tím, kolik se reálně učím, ne s kalendářem). Pro rychlé naučení dávky
slouží cílený režim (§10.2), kde je přítok uvolněný úplně.

### 6.2 Pořadí zavádění nových
1. **Nejnověji přidaná první** (`-added`) – čerstvé slovo si pamatuju v kontextu, kdy jsem
   ho přidával, tak ho chytím hned. (Pozn.: „nejnovější" = podle reálného času přidání.)
2. Při shodě: vyrovnání směrů cs/fw (méně zavedený směr dřív).
3. **Vynech naposledy zobrazené slovo** – jinak se oba směry čerstvě přidaného slova zavedou
   hned po sobě (cs→fw za 2 s). Oba směry se zavedou, ale s odstupem.
4. Dozrálý sourozenec se pak schová (§8).

---

## 7. Výběr karty v session (algoritmus)

Session = „zapnu a učím se, dokud nepřestanu". Žádný předpoklad o délce. V každém kroku se
vybere jedna karta podle pořadí (vynech slovo zobrazené naposledy a schované karty):

```
1. Je něco ve frontě UČENÍ po termínu?        → vezmi s NEJMENŠÍM m (tie: nejbližší dueAt).
   (čerstvě propadlá slova mají malé m → vrací se přednostně, nezapadnou za backlog)
2. Smí se zavést nové? (≠ poslední slovo) a:
   – aktivních < WORKSET, NEBO
   – cílený režim (§10.2), NEBO
   – už ≥8 karet v session a ≥TRICKLE od posledního nového   → zaveď nové (nejnovější první).
3. Jinak: je něco ve frontě OPAKOVÁNÍ
   po termínu?                                 → vezmi nejvíc opožděné (nejnižší R).
4. Jinak:
   – v cílené sekci/cram režimu (§10) → akceleruj (nejdéle neviděné, ≠ poslední),
   – jinak konec session (vše dohnané).
```

Vlastnosti:
- **Opakování po termínu mají přednost po mezeře:** po pauze je aktivní pool plný opožděných
  slov z učení (krok 1) a zbytek poolu zaplněn → nová se negenerují (krok 2 zavřený) →
  servírují se opakování. Tím se po mezeře „nejede dál", ale **dohání**.
- **Nová netrpí hladem ani při velkém backlogu:** přísun nových je řízen velikostí
  aktivního poolu, ne tím, kolik je opakování → nová prokapávají rychlostí graduací.

---

## 8. Sourozenci (oba směry téhož slova)

- Když jeden směr **dozraje** (`m ≥ GRAD`), druhý směr se **schová do dalšího dne**
  (`buriedUntil = zítra`).
- Směry ve fázi **učení** (`m < GRAD`) se **neschovávají** – ať se dají oba aktivně drilovat.
- Cíl: jakmile slovo umíš v jednom směru na denní úrovni, neukazovat oba směry týž den;
  v aktivním drilu naopak oba klidně vedle sebe.

---

## 9. Cílová retence (posuvník)

Velká sada generuje hodně opakování. Délku intervalů – a tím denní zátěž – řídí cílová retence:
```
K = ln(retence) / ln(0.9)            dueAt = lastReviewed + m · K
```
- retence **0.90** → `K≈1.0` (intervaly „natěsno", víc opakování),
- retence **0.80** → `K≈2.1` (delší intervaly, méně opakování, stabilní backlog).

Doporučení: posuvník **0.80–0.90**, default ~0.85 pro velkou sadu. Úspěšnost zůstává ~89–91 %.

---

## 10. Režimy

### 10.1 Údržba (default)
Bez filtru. Plánovač dle §7. Krátké nepravidelné session; opakování po termínu první,
nová prokapávají dle pracovní sady.

### 10.2 Cílená sekce / unit („nauč to teď")
- Všechny fronty **omezeny na vybranou sekci**.
- Přísun nových **uvolněný** (drilluju ten unit, ne zbytek sady).
- Doporučený default „dokud neumím": **kola s odstupem** – pracovní sada drží ~`WORKSET`
  slov, session přirozeně skončí, až je unit protočený; vrátíš se za chvíli. **Trvanlivé.**

### 10.3 Cram („rychle před testem", volitelné)
- Pořád dotahuje slova dopředu (i předčasně, s povoleným růstem) → unit „naučen" na jeden zátah.
- **Pozor:** je to **mělké** (iluze biflování – intervaly nafouknuté bez odstupu). V UI jasně
  odlišit od trvanlivého režimu. Žádné hamrování jedné karty (rotace, ne 2× po sobě).

---

## 11. Migrace ze starého (count‑based) stavu

Jednorázově při přechodu:
- **strength → počáteční `m`:** `{0: 60 s, 1: 20 min, 2: 4 h, 3: 2 dny, 4: 10 dní}`;
  box 4 = `retired`.
- Oba směry se seedují samostatně z dosavadního stavu.
- `dueAt` migrovaných slov **rozprostřít do prvních ~3 dnů** (NE všechno po termínu naráz) –
  jinak vznikne vlna, co se nestihne projít, a kaskáduje do selhání.

---

## 12. Parametry (výchozí hodnoty)

| Parametr | Default | Poznámka |
|---|---|---|
| `MIN_M` | 10 s | minimální interval |
| `INIT_M` | 30 s | po prvním Vím (nové) |
| `GRAD` | 1 den | hranice fronty učení/opakování |
| `LEARN_ACTIVE` | 10 min | hranice aktivního drilu (pracovní sada) |
| `G_MIN` / `G_MAX` | 2.0 / 4.0 | rozsah růstu při Vím |
| `LAPSE` | 0.35 | propad po Nevím (proporční) |
| `RELEARN` | 30 s | strop intervalu po Nevím – propadlé slovo se vždy vrátí brzy |
| `M_CAP` | 360 dní | strop → Naučeno |
| `WORKSET` | 8–10 slov | „Pestrost rotace" (posuvník) |
| `TRICKLE` | 25 karet | garantovaný přítok 1 nového na N karet (i při plném poolu) |
| úvod session bez nových | 8 karet | než se trickle „nastartuje" (kvůli „opakování první") |
| cílová retence | 0.85 | posuvník 0.80–0.90 |

---

## 13. Otevřené otázky / zatím nerozhodnuto

- Přesná velikost `WORKSET` defaultu a zda ji ladit zvlášť pro údržbu vs. cílený režim.
- Zda v cílené sekci nechat `WORKSET` = velikost sekce (drilovat celý unit naráz) vs. ~10 v kolech.
- Chování cram tlačítka v UI (pojmenování, varování o mělkosti).
- ~~Zda zavádět oba směry naráz, nebo reverz zdržet o den~~ → **rozhodnuto:** oba směry naráz,
  ale s odstupem (zavádění vylučuje poslední slovo, §6.2).
- Doladění `TRICKLE` (25) – příliš nízké = nová se sypou rychle i při backlogu; příliš vysoké = pomalé.
- Strop počtu opakování na session (zatím řízeno časem session, ne pevným stropem).

---

## 14. Changelog

| Verze | Datum | Změna |
|---|---|---|
| 0.1 | 27. 6. 2026 | První ucelená specifikace na základě návrhu a simulací (time‑based `m` v sekundách, dvě fronty, pracovní sada / per‑session‑agnostické nové, růst dle R, měkký propad, sourozenci, retence, migrace, režimy). |
| 0.2 | 27. 6. 2026 | Po prohnání testovací procedurou: (1) přidán **garantovaný přítok nových (trickle)** – bez něj se na velké sadě nová slova na pozadí vůbec nezavedla (UC‑7/8 = 0); (2) **zavádění nových vylučuje poslední slovo** – jinak oba směry čerstvého slova hned po sobě. Doplněny parametry `TRICKLE` a úvodní okno session. Rozhodnuta otázka obou směrů. |
| 0.2 → app v96 | 27. 6. 2026 | Oprava re-drilu po Nevím: (1) přidán strop RELEARN – bez něj silné slovo po Nevím spadlo jen úměrně (×0,35) na minuty/hodiny a v session se nevrátilo; (2) učící fronta nově řadí nejmenší m první, aby se čerstvě propadlá slova vracela přednostně, ne až za zpožděným backlogem. Ověřeno na datech: návrat propadlého slova klesl z ~300 s / nikdy na ~16 s (4 karty); suite zůstává 20/20. |
| 0.2 → app v95 | 27. 6. 2026 | Algoritmus **zapojen do `index.html` (v95)**: starý count‑based plánovač nahrazen modulem (inline), jednorázová migrace `strength/box → m/dueAt` s rozprostřením do ~2 dnů, nastavení zúženo na **Pestrost** (workSet) + **Jak natvrdo to umět** (retence 80–90 %). Algoritmus beze změny (JS port prošel testy 20/20 i smoke‑testem na reálných datech). |
