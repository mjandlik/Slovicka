# Slovíčka – Testovací specifikace plánovače (regrese)

> Podle tohoto dokumentu se **vždy znovu otestuje každá nová verze plánovacího algoritmu**.
> Vznikl shrnutím návrhu a testů z 27. 6. 2026. Pokud kterýkoli test selže pod uvedený práh,
> algoritmus se nenasazuje, dokud se příčina nevyřeší (nebo se vědomě a zdokumentovaně upraví práh).
>
> **Revize 27. 6. 2026 (po 1. plném proběhnutí na algoritmu v0.2):** opraveny definice A6/A7
> (omezují *zavádění nových*, ne celkový pool; sourozenci jen v ustálené opakovací fázi), prahy
> UC‑1 (ustálený stav, retence 0,85) a UC‑4 (≥80 % pro trvanlivý režim), měření UC‑5 (back‑to‑back
> jen uvnitř session), definice UC‑9 (no‑flood místo „nikdy nové při plném poolu" – kvůli trickle),
> rozšířeny pasti C3 (chronicky plný pool) a C5 (oba směry hned po sobě). Referenční hodnoty
> doplněny u jednotlivých UC.

---

## 0. Účel a princip

Plánovač řídí, **kdy se každé slovíčko vrátí k procvičení**, na základě jediné veličiny
**míra naučení `m` = interval v sekundách**. Tlačítka *Vím / Nevím* jsou jen okamžitý signál,
který `m` upraví; `m` pak určuje návrat. Sekundy jsou nutné, protože učení jede rychle
(~2 s na slovo, které umím).

Cílem testů je ověřit, že nová implementace:
1. drží **mechanické invarianty** plánovače (část A),
2. zvládá **všechny reálné use casy** uživatele (část B),
3. nespadne do žádné **známé pasti** (část C),
4. má rozumnou **kapacitu a kalibraci** na velké sadě (část D).

---

## 1. Testovací data

| Soubor | Obsah |
|---|---|
| `slovicka-zaloha-2026-06-27_10-12.json` (**primární**) | 453 slov, 448 EN, 166 viděných/​směr, smíšené síly (0–4), struktura `dir.{cs,fw}` |
| testovací unit | sekce **„Your Project"** = 25 slov = 50 karet (oba směry) |

- **Karta** = (slovo × směr). Každé slovo má dva směry `cs` a `fw` s **nezávislou** mírou.
- Síla (strength 0–4) ze staré verze se používá jen pro **migraci** na počáteční `m`.

---

## 2. Referenční parametry algoritmu

Tyto hodnoty jsou výchozí; test je bere jako konfiguraci, ne jako fixní pravdu.

| Parametr | Hodnota | Význam |
|---|---|---|
| `MIN_M` | 10 s | minimální interval (po Nevím / nové selhané) |
| `INIT_M` | 30 s | interval po prvním Vím u nového slova |
| `GRAD` | 1 den | hranice mezi frontou **učení** (`m<GRAD`) a **opakování** (`m≥GRAD`) |
| `LEARN_ACTIVE` | 600 s (10 min) | hranice „aktivního drilu" pro pracovní sadu |
| `G_MIN … G_MAX` | 2.0 … 4.0 | rozsah násobitele při Vím |
| `LAPSE` | 0.35 | propad `m` po Nevím |
| `M_CAP` | 360 dní | strop → karta se „retiruje" (Naučeno) |
| `WORKSET` (Pestrost) | ~8–10 slov | kolik slov držet v aktivním drilu naráz |
| cílová retence | 0.80–0.90 (posuvník) | delší intervaly = nižší zátěž velké sady |

**Klíčové vzorce**
- Retrievabilita: `R = 0.9^(elapsed / m)`.
- Vím & dozrálé (`now≥dueAt`): `m ← m × (G_MIN + (G_MAX−G_MIN)·(1−R))` (nižší R ⇒ větší skok).
- Vím & předčasně (`now<dueAt`): **bez růstu** (anti‑inflace). Výjimka: cram režim.
- Nevím: `m ← max(MIN_M, m × LAPSE)`.
- `dueAt = lastReviewed + m`. Cílová retence: `dueAt = lastReviewed + m × K`, `K = ln(retence)/ln(0.9)`.

**Politiky**
- **Dvě fronty:** učení (`m<GRAD`, řazení podle nejbližšího `dueAt`) odděleně od opakování
  (`m≥GRAD`, řazení nejvíc opožděné = nejnižší R, se stropem). Fronty se **nemíchají**.
- **Otevření session:** nejdřív opakování po termínu, pak nová.
- **Přísun nových = pracovní sada:** nové slovo se zavede, jen když je v aktivním drilu
  (`m<LEARN_ACTIVE`) **méně než `WORKSET` slov**. Žádné „za den" ani „za session".
- **Pořadí nových:** **nejnověji přidaná první** (`-added`), pak vyrovnání směrů cs/fw.
- **Sourozenci:** když jeden směr dozraje (`m≥GRAD`), druhý směr se schová do dalšího dne;
  směry ve fázi učení (`m<GRAD`) se neschovávají.
- **Migrace:** strength→`m` `{0:60s, 1:20min, 2:4h, 3:2dny, 4:10dní}`, box 4 = retired;
  `dueAt` migrovaných slov **rozprostřít do prvních ~3 dnů** (žádná vlna „vše naráz").

---

## 3. Simulační harness (jak testovat)

Plánovač nelze testovat samostatně – potřebuje **model uživatelovy paměti**, jinak jsou
výsledky nesmyslné (viz past C1/C2). Harness je proto definovaný takto a **musí zůstat stejný**
napříč verzemi, aby byly výsledky srovnatelné.

### 3.1 Skrytá pravá paměť učícího se (`Strue`, nezávislá na `m`)
- Počáteční `Strue` u viděných slov dle síly: `{0:30min, 1:6h, 2:1den, 3:4dny, 4:14dní}` × `random(0.8,1.4)`.
- Pravděpodobnost vybavení při zobrazení:
  - nové slovo (poprvé): `p = 0.55`,
  - jinak: `p = 0.9^(elapsed / Strue)`.
- Tah: `recall ~ Bernoulli(p)`.
- Po Vím: `Strue ← max(Strue, 3600) × (1.6 + 1.0·(1−R))`.
- Po Nevím: `Strue ← max(600, Strue × 0.5)`.

### 3.2 Čas
- Cena za kartu: **2 s** (Vím) / **4 s** (Nevím).
- Session = `(start_time, duration)`. Uvnitř se vybírají karty dle politik, dokud
  nevyprší čas **nebo** není co dělat. Délka session se může lišit a **dopředu se nezná**.

### 3.3 Migrace v simulaci
- `m` ze síly dle tabulky výše; `Strue` realisticky (3.1); `dueAt = T0 + random(0, 3 dny)`,
  `lastRev = dueAt − m`. (Čas migrace **musí** být navázán na první session, ne na 0 – viz past C2.)

### 3.4 Metriky, které harness počítá u každého běhu
- úspěšnost u dozrálých (a po pásmech R),
- ukázky rozšiřování `m`, násobitele při Vím dle R, propad po Nevím,
- per‑session: učení/opakování/nová, opakování‑po‑termínu na startu,
- velikost aktivního poolu, pořadí zavádění nových,
- porušení pravidla sourozenců, finální rozložení `m`, trend backlogu.

---

## 4. Část A – Mechanické invarianty (musí platit vždy)

Měří se na jednom „zdravém" plném běhu (plná sada, ~18–20 dní, 3× session/den po ~8 min,
vynechané 2 dny uprostřed).

| ID | Invariant | Očekávání / práh | Referenční hodnota (27.6.) |
|---|---|---|---|
| A1 | **Rozšiřování intervalu** | `m` při sérii Vím monotónně roste sekundy→minuty→hodiny→dny | `10→22→48→180→780→3120→9000→…` |
| A2 | **Růst dle opožděnosti** | násobitel klesá s R; R≈0 ≫ R≈0.9 | R≈0.9 → ×2.2; R≈0.0 → ×4.0 |
| A3 | **Nevím = měkký propad** | `m×0.35`, návrat v řádu minut, min 10 s | ×0.35, medián návratu ~2 min |
| A4 | **Kalibrace** | úspěšnost u dozrálých **85–95 %** | 93 % |
| A5 | **Dvě fronty drží** | úspěšnost ve fázi učení **≥ 80 %** (nikdy kolaps) | 92 % |
| A6 | **Sourozenci** | 0 případů, kdy se oba směry téhož slova objeví tentýž den a **oba jsou už ve fázi opakování** (`m≥GRAD` na startu dne). Den první graduace, kdy je aspoň jeden ještě v učení, je **povolen**. | 0 (přechody u graduace povoleny) |
| A7 | **Brána pracovní sady drží** | **Žádné nové slovo se nezavede, dokud je aktivních (`m<LEARN_ACTIVE`) ≥ `WORKSET`.** (Pozn.: celkový aktivní pool *smí* být kvůli migraci/propadům větší než `WORKSET` – omezuje se jen *zavádění nových*, ne celkový počet aktivních.) | 0 zavedení při plném poolu |
| A8 | **Nejnovější první** | pořadí zavádění klesající dle `added` | [24,23,22,21,…] |
| A9 | **Retire na stropu** | karta s `m≥M_CAP` se retiruje | ano |

---

## 5. Část B – Use‑case scénáře

Každý scénář: **Předpoklady → Postup → Očekávané výsledky → Kritérium PASS**.

### UC‑1 — Náhodné učení backlogu, pár minut 2× denně
- **Předpoklady:** plná migrovaná sada, rozprostřená.
- **Postup:** session ~3–5 min, 2×/den, několik dní, bez filtru, politika pracovní sady + trickle.
- **Očekávané:** za 4 min se probere ~50–100 karet (hlavně dril); v **ustáleném stavu**
  (po odeznění migrační vlny) úspěšnost ~85–90 % a backlog opakování malý a stabilní.
  Během migrační vlny smí být úspěšnost nižší a backlog krátkodobě vyšší. Nová prokapávají.
- **PASS:** úspěšnost **ustáleně (pozdní dny) ≥ 85 %**; backlog se **stabilizuje** (pozdní
  průměr < ~1,3× maxima); nová > 0. Na velké sadě měřit při retenci ~0,85 (viz část D).
- **Ref. (27.6.):** retence 0,85 → ustáleně 91 %, backlog 0→17, nová 112.

### UC‑2 — Několikadenní mezera + návrat
- **Předpoklady:** pár dní učení, pak 3–4 dny pauza.
- **Postup:** první session po pauze.
- **Očekávané:** otevře se **opakováními po termínu jako prvními** (desítky), nová až potom;
  úspěšnost na opožděných nižší (~74 %, reálné zapomínání); přes 2–3 session backlog klesá
  (např. 171→105→33); žádné zahlcení (drží se strop opakování).
- **PASS:** **0 nových** zobrazeno před opakováním, pokud je co opakovat; backlog v dalších
  session **striktně klesá**; žádná session nepřekročí strop opakování.

### UC‑3 — 20 min učení backlogu (delší session)
- **Předpoklady:** přítomný backlog.
- **Postup:** jedna 20min session.
- **Očekávané:** prožene ~400–430 karet za 18–20 min; backlog výrazně stažen.
- **PASS:** počet karet ≈ doba/​(2–4 s); backlog po < backlog před.

### UC‑4 — Intenzivní učení sekce „dokud neumím" (kola s odstupem – DEFAULT)
- **Předpoklady:** unit 25 slov = 50 karet, filtr sekce, `WORKSET≈10`.
- **Postup:** open‑ended session různé délky; session **přirozeně skončí**, až je unit
  „protočený" (nic není po termínu).
- **Očekávané:** pool ≤ `WORKSET`; směry vyrovnané; unit graduuje **postupně přes kola**;
  úspěšnost ~86 % (trvanlivé); nejnovější první.
- **PASS:** brána pracovní sady drží (žádné nové při aktivních ≥ `WORKSET`); |cs−fw| ≤ ~10 %;
  při dostatku kol **≥ 80 %** unitu dosáhne `m≥1 den`; úspěšnost **≥ 80 %** (trvanlivý režim
  obětuje okamžitou úspěšnost za odstup).
- **Ref. (27.6.):** grad 50/50, recall 87 %, pool max 11, cs:fw 324:321.

### UC‑5 — Intenzivní sekce: cram „na jeden zátah" (VOLITELNÉ)
- **Postup:** sekce, režim accelerate (dotahování dopředu, růst i předčasně).
- **Očekávané:** unit graduuje ~za jedno sezení, okamžitá úspěšnost ~99 % – ale **označeno
  jako mělké** (iluze biflování, intervaly nafouknuté). Směry vyrovnané, žádná karta
  nehamruje (ne 2× po sobě).
- **PASS:** unit graduuje (≥ 90 %); |cs−fw| ≤ ~10 %; **žádná karta 2× po sobě *uvnitř session***
  (měřit jen dvojice s odstupem < 60 s; přechody mezi session se nepočítají); v UI zřetelně
  odlišeno od trvanlivého režimu.
- **Ref. (27.6.):** grad 50/50, recall 98 %, cs:fw 347:345, back-to-back 0.

### UC‑6 — Přidání dávky (unit) CÍLENĚ („nauč to teď")
- **Předpoklady:** import 25slovného unitu jako nová; režim sekce, strop nových zrušen.
- **Očekávané:** celý unit naučen na denní intervaly za **~2–5 dní**, **~6–7 min/den**,
  úspěšnost ~95 %, směry vyrovnané (~297:286).
- **PASS:** **100 %** unitu graduuje; úspěšnost ≥ 90 %; směry vyrovnané.

### UC‑7 — Přidání dávky MIMOCHODEM (na pozadí, bez filtru)
- **Předpoklady:** import unitu jako nová do zaneprázdněné sady; normální mix. **Pozor (harness):
  „nejnovější" se řídí reálným časem přidání – `added` importu musí být > všech stávajících
  timestampů**, jinak se import tváří jako nejstarší a nezavede se.
- **Očekávané:** díky **trickle** se unit **zavede a naučí**, nejnovější‑první mu dá přednost
  před starými neviděnými. Cílený režim (UC‑6) je rychlejší, ale i na pozadí to **doběhne**.
- **PASS:** unit **postupuje** (zavedeno > 0 – ochrana proti pasti C3); přísun nových nenulový.
- **Ref. (27.6.):** za 30 dní zavedeno 50/50, graduováno 50/50 (celkem 306 nových v sadě).

### UC‑8 — Přidávání po jednom (překladač, 1–2 slova nárazově)
- **Předpoklady:** sem tam přidat 1–2 nová slova do údržby.
- **Očekávané:** nově přidané vstoupí do pracovní sady (nejnovější‑první → chytí se brzy),
  proběhnou drilem a graduují; nenaruší opakování; **neuváznou** za backlogem.
- **PASS:** přidané slovo se **zavede a postupuje** (díky trickle i při plném poolu); do
  několika dní dosáhne `m≥1 den`.
- **Ref. (27.6.):** z 10 přidaných slov zavedeno 20/20 karet, graduováno 20/20.

### UC‑9 — Open‑ended / proměnná délka session (délka se NEZNÁ dopředu)
- **Předpoklady:** náhodné délky 1–40 min, nepravidelné časy, mezery.
- **Očekávané:** brána pracovní sady drží (nová se nezavádějí, dokud je aktivních ≥ `WORKSET`);
  **trickle** smí pustit ojedinělé nové i při plném poolu, ale **nezaplaví** (podíl nových
  v session zůstává nízký); počet nových škáluje s **kolik se reálně učím**; zastavení kdykoli
  = konzistentní stav.
- **PASS:** žádné nové při aktivních ≥ `WORKSET` *mimo trickle*; **podíl nových v žádné session
  nepřekročí ~35 %** (no‑flood); **žádný fixní počet nových** na den ani session.
- **Ref. (27.6.):** max. podíl nových v session 15 %.

### UC‑10 — Migrace ze starého (count‑based) stavu
- **Předpoklady:** reálná záloha se sílami; mapování strength→`m`; rozprostření `dueAt` do 3 dnů.
- **Očekávané:** **žádná vlna „vše po termínu" v den 0**; migrační vlna se rozloží do ~3–4 dnů
  (těžší ~15–19 min/den), pak ustálení ~6–7 min/den; úspěšnost se vrátí k ~90 %; žádný kolaps.
- **PASS:** žádná session v den 0 nemusí zpracovat > strop opakování; úspěšnost ≥ 88 % do ~10. dne.

---

## 6. Část C – Regresní pasti (co se NESMÍ stát)

Tyto chyby se během vývoje reálně objevily. Každý nový algoritmus musí být vůči nim ohlídaný.

| ID | Past | Projev | Strážní podmínka |
|---|---|---|---|
| C1 | **Jedna fronta** (míchání drilu se sekundami a denního backlogu) | čerstvě naučené uvázne za stovkami opožděných → R→0 → **úspěšnost spadne na ~3 %** | A5: úspěšnost učení ≥ 80 %; dvě oddělené fronty |
| C2 | **Migrace „vše po termínu naráz"** | krátké intervaly nestihnou projít → kaskáda selhání | UC‑10: rozprostřít `dueAt` do ~3 dnů; čas migrace navázán na 1. session |
| C3 | **Nová slova se neučí** – ať „při backlogu nezaváděj nová", nebo brána pracovní sady, která se na velké sadě (migrace + propady) **nikdy neotevře** | nová slova se neučí vůbec (**0/50**) | UC‑7/UC‑8: **trickle** – garantovaný přísun 1 nového na ~25 karet i při plném poolu |
| C4 | **Strop nových „za den" / „za session"** | špatně na nepravidelné a open‑ended učení | UC‑9: přísun řízen **pracovní sadou**, ne kalendářem/​session |
| C5 | **Cram „vracej nejslabší donekonečna"** + **oba směry nového hned po sobě** | hamrování pár karet, rozhození směrů (cs:fw 292:3061); cs→fw za 2 s | UC‑5: rotace nejdéle neviděných; **zavádění nových i cram vylučují poslední slovo** |
| C6 | **Předčasný růst v běžném režimu** | „Vím to teď" hned po zobrazení nafoukne interval (anti‑inflace selže) | předčasné Vím bez růstu mimo cram |

---

## 7. Část D – Kapacita a kalibrace (velká sada)

Sada má ~900 karet (oba směry). Tolik opakování krátké nepravidelné session nemusí pokrýt –
**není to chyba plánovače, je to matematika velikosti sady vs. času.** Řídí se cílovou retencí.

| Režim | Úspěšnost | Backlog opakování | Verdikt |
|---|---|---|---|
| 8min ×2/den, retence 0.90 | 93 % | roste (0→~35) | OK, ale drift nahoru |
| 8min ×2/den, retence 0.85 | 92 % | roste mírně (0→~17) | OK |
| 8min ×2/den, retence **0.80** | 90 % | roste nejméně (0→~13) | doporučeno pro velkou sadu |

- **PASS kalibrace:** úspěšnost **90–93 %** napříč nastaveními.
- **Doporučení:** cílová retence jako posuvník; default ~0.85 pro velkou sadu.
- Backlog absolutně malý (≤ ~35) a s nižší retencí roste pomaleji – tj. **retence řídí zátěž**.

---

## 8. Postup spuštění regrese (jak prohnat nový algoritmus)

1. **Načti primární zálohu** a postav karty (slovo × směr) s migrací dle §2.
2. **Nasaď model paměti** dle §3 (beze změny – kvůli srovnatelnosti).
3. **Spusť část A** (zdravý plný běh) → vyplň tabulku invariantů A1–A9.
4. **Spusť UC‑1 … UC‑10** s jejich rozvrhy session → vyhodnoť PASS/FAIL dle prahů.
5. **Projdi pasti C1–C6** – ke každé existuje strážní podmínka v některém UC/invariantu;
   ověř, že je splněná.
6. **Spusť kapacitní tabulku (D)** na třech retencích.
7. **Výstup:** tabulka PASS/FAIL + naměřené hodnoty vedle referenčních. Jakýkoli FAIL = blok
   nasazení, dokud se nevyřeší nebo vědomě neupraví práh (se zápisem proč).

---

## 9. Akceptační kritéria (souhrn prahů)

Algoritmus je **přijatelný**, pokud současně:
- A1–A9 splněny (zejména A4 úspěšnost 85–95 %, A5 ≥ 80 %, A7 pool omezený);
- UC‑1 až UC‑10 PASS;
- žádná z pastí C1–C6 se neprojeví;
- kapacita (D): úspěšnost 88–93 % a backlog **stabilizovatelný** nižší retencí;
- napříč všemi scénáři: **žádný kolaps úspěšnosti**, **žádné zahlcení nových**,
  **opakování po termínu vždy přednostně**, **stav konzistentní při zastavení kdykoli**.

---

### Příloha – slovníček
- **`m` / míra naučení** – interval do dalšího návratu (sekundy).
- **R / retrievabilita** – odhad „jak si to teď pamatuju".
- **fronta učení / opakování** – `m<GRAD` (dril na čas) vs `m≥GRAD` (denní, nejvíc opožděné první).
- **pracovní sada / Pestrost** – kolik slov držet v aktivním drilu naráz; řídí přísun nových.
- **graduace** – přechod karty na `m≥GRAD` (1 den).
- **retire / Naučeno** – `m≥M_CAP` (360 dní).
