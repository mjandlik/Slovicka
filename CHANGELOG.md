# Changelog

Historie verzí aplikace (`APP_VER` v `index.html`). Nejnovější nahoře.

Datování odpovídá vývoji z 27.–28. 6. 2026. Starší počtový (count‑based) plánovač byl ve v95
nahrazen časovým plánovačem „míra naučení" (viz [`docs/ALGORITHM.md`](docs/ALGORITHM.md)).

---

## v110
- Import AI vět: párování nejdřív podle `id` + slova, pak podle slova (`lang` + `foreign` + `cs`),
  samotné `id` jen když je jednoznačné – zálohy mohou mít duplicitní `id`.

## v109
- **AI věty při učení** (viz [`docs/SENTENCES.md`](docs/SENTENCES.md)):
  - Sync načte i soubor s větami (`slovicka_vety_….json`, `type: "slovicka-vety"`) – věty
    se připíšou ke slovům (`aiExamples`), pokrok se nemění.
  - Po 2× Vím u karty se místo slovíčka občas ukáže věta (cizí ↔ česká); Vím/Nevím se počítá
    slovíčku, plánovač beze změny.
  - Nastavení: **Věty při učení** (zap/vyp) a **Jak často věta** (25/50/75/100 %, výchozí 50 %).
  - Merge zálohy zachovává `aiExamples`.

## v108
- **Chytřejší automatická záloha** (místo zálohy po každém slovíčku z v107):
  - záloha po každém **N‑tém novém slovíčku** (výchozí 5; Nastavení → Automatická záloha:
    Vypnuto / 1 / 3 / 5 / 10). Slovo, které už ve slovníku bylo, se nepočítá; jedno ＋ do více
    slovníků = 1 slovo.
  - záloha **při startu appky** – při prvním klepnutí po otevření, jen pokud se od poslední
    zálohy něco změnilo (pokrok i slovíčka).
  - každá záloha (automatická i ruční) vynuluje počítadlo; tlačítko ukazuje čekající slova,
    např. „⬇ Záloha (3)".

## v107
- **Automatická záloha po přidání slovíčka:** tlačítko **＋** v Překladači i **Uložit** v okně
  „Nové slovíčko" po uložení rovnou stáhne zálohu do složky Stažené (Android). Obsah je stejný
  jako u ruční Zálohy (včetně pokynů pro AI).
- **Kratší název zálohy:** `slov_RRRRMMDD_HH_NN.json` (např. `slov_20261206_14_03.json`),
  NN = pořadové číslo v rámci hodiny. Platí i pro ruční Zálohu (dříve
  `slovicka-zaloha-RRRR-MM-DD_HH-MM.json`).

## v106
- Posuvník **„Jak natvrdo to umět" (cílová retence)** rozšířen dolů na **70 %** (dříve 80–90 %).
  Nižší retence = delší intervaly a méně opakování; užitečné s plynulým přísunem nových slov.
  Výchozí hodnota zůstává 85 %.

## v105
- Tlačítka **edit (✎)** a **„nenabízet" (⊘)** na kartičce vrácena na původní velikost
  (ve v103 se omylem zvětšila, protože sdílí třídu s tlačítkem výslovnosti).
- Tlačítko **výslovnosti (🔊)** zmenšeno na 0,75× velikosti z v103 (vlastní pravidlo `#cardSay`).

## v104
- **Plynulý přísun nových slov** (přepínač, výchozí zapnuto): dokud existují nenaučená slova,
  učení neskončí a místo „Hotovo" nabídne další nové slovo. Normální priorita zůstává; nové se
  zavede, teprve když by session jinak skončila.

## v103
- Ikona **výslovnosti** na kartičce v učení 2× větší. (Vedlejší efekt: zvětšila i ✎ a ⊘ –
  opraveno ve v105.)

## v102
- **Doplňování výslovnosti** (IPA z anglického slovníku dictionaryapi.dev, bez AI): tlačítko
  „Doplnit chybějící výslovnosti" v Nastavení, plus automatické dohledání u nového slova a líně
  při zobrazení kartičky. Cache + příznak u nenalezených (nezkouší dokola).

## v101
- Oprava **ztráty výslovnosti při synchronizaci**: merge ve větvi „novější vyhrává" přepisoval
  celé slovo a mohl vymazat existující `pron`/`pos`, když je importovaný soubor neobsahoval.
  Nově se výslovnost a slovní druh zachovají, pokud je import nemá.

## v100
- Kompaktnější hlavička záložky Slovíčka – tlačítka Záloha / Sync / Auto sloučena do jedné řady
  malých tlačítek, menší „Nové slovíčko", těsnější okraje.

## v99
- **Pestré písmo** při učení: náhodný font / velikost / barva slova na kartičce (přepínač).
- **Automatické ukládání** do pevného souboru přes File System Access API (handle uložený
  v IndexedDB); na iOS nepodporováno → fallback na ruční zálohu.

## v98
- **Odstup mezi směry téhož slova** (`SESS_GAP = 5`): mezi oběma směry jednoho slova je teď
  aspoň 5 jiných kartiček; u malé sady se odstup plynule zkrátí.

## v97
- **Příkladové fráze** přepsány na cache model: dohledají se jednou (Tatoeba → dictionaryapi),
  uloží se ke slovu, u prázdných výsledků příznak; líné dohledání při otočení a při uložení.

## v96
- Oprava **re‑drilu po „Nevím"**: přidán strop `RELEARN = 30 s`. Bez něj silné slovo po Nevím
  spadlo jen úměrně (×0,35) na minuty až hodiny a v session se nevrátilo. Učící fronta nově řadí
  nejmenší `m` první, aby se čerstvě propadlá slova vracela přednostně.

## v95
- **Zapojen časový plánovač „míra naučení"** (nahradil starý count‑based). Jednorázová migrace
  `strength/box → m/dueAt` s rozprostřením do ~2 dnů. Nastavení zúženo na **Pestrost rotace**
  (`workSet`) a **Jak natvrdo to umět** (cílová retence).
