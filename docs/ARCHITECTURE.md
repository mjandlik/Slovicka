# Slovíčka – Architektura aplikace

Popis stavby aplikace pro další vývoj. Doplňuje [`ALGORITHM.md`](ALGORITHM.md) (plánovač)
a [`TESTING.md`](TESTING.md) (regresní testy plánovače).

---

## 1. Princip: jeden soubor

Celá aplikace je **jediný `index.html`** – HTML, CSS (`<style>`) i JavaScript (`<script>`)
pohromadě. Důvody:

- **GitHub Pages** servíruje statické soubory; jeden soubor = žádný build, žádné závislosti.
- Snadné zálohování, verzování a nasazení (přepíše se jeden soubor).

Omezení, které z toho plyne: změny se dělají přímo v `index.html`; je proto vhodné hlídat
velikost a držet moduly oddělené aspoň komentářovými sekcemi (viz §3).

---

## 2. Rozložení `index.html`

| Část | Obsah |
|---|---|
| `<head>` | meta, odkaz na `manifest.webmanifest`, PWA ikony, Google Fonts |
| `<style>` | CSS proměnné (tmavé téma: `--bg`, `--ink`, `--line`…), rozložení, kartičky |
| `<body>` | panel jazyků, lišta záložek a 6 „views" (viz níže) |
| `<script>` | veškerá logika v jednom bloku (~160 funkcí) |

**Views (záložky):** `view-translate` (Překladač), `view-learn` (Učení), `view-list` (Seznam),
`view-stats` (Statistiky), `view-settings` (Nastavení), `view-guide` (Nápověda). Přepínání
řeší `showView()` v sekci *View switching*.

Konstanta **`APP_VER`** a text ve `<span id="verTag">` drží číslo verze – obojí se musí při
každé změně zvýšit společně.

---

## 3. Modulová mapa (komentářové sekce ve `<script>`)

| Sekce | Odpovídá za |
|---|---|
| **Storage** | klíč `slovicka_v1`, načtení/uložení slov, migrace starých polí (`migrateWord`) |
| **Languages** | definice 5 jazyků (`LANGS`), aktivní jazyk, `deck()` = slova aktivního jazyka |
| **Sections** | sekce/unity (přiřazení slov, přejmenování) |
| **Toast** | krátká hlášení |
| **Speech (pronunciation)** | přehrání výslovnosti přes Web Speech API (`speak`, `speakCard`) |
| **Direction & language switching** | směr kartičky (cs/fw/auto), přepínání jazyka |
| **Translate engine** | překlad přes Google Translate `gtx` (bez klíče) |
| **Save word** | uložení přeloženého slova do zvolené sekce (`addEntry`, `addWord`) |
| **Word list** | seznam slov, filtry podle fáze, značky 🔊 / ⊘ / ✕ |
| **Backup: export + Sync** | export JSON (s výběrem umístění) a obousměrný merge (`mergeWords`) |
| **AI věty** | import souboru s větami (`importSentences`), výběr věty pro kartu (`chooseSentence`), viz `SENTENCES.md` |
| **Pestré písmo** | náhodný font/velikost/barva slova při učení |
| **Automatické ukládání** | File System Access API + handle v IndexedDB (`slovicka-fs`) |
| **Doplnění výslovnosti** | IPA z dictionaryapi.dev (`ensurePron`, `backfillPron`), bez AI |
| **Plánovač „míra naučení"** | časový spaced‑repetition plánovač (viz `ALGORITHM.md`) |
| **Example phrases** | příkladové fráze (Tatoeba → dictionaryapi), cache u slova |
| **Statistics** | přehledové statistiky |
| **Settings UI** | posuvníky a přepínače (`SETTING_DEFS`, `SETTINGS_DEFAULTS`) |
| **View switching** | přepínání záložek |
| **init** | start: jazyk, hlasy, perzistence, PWA, auto‑save, posluchače |
| **silent auto-update** | po vydání nové verze se appka sama tiše načte znovu |

---

## 4. Datový model

### Slovo
```js
{
  id, lang,            // 'en' | 'de' | 'es' | 'it' | 'el'
  foreign, cs,         // cizí slovo, český překlad
  pron, pos,           // výslovnost (IPA), slovní druh
  added, due,          // časy (ms)
  sections: [...],     // názvy sekcí/unitů
  ex, exState, exTry,  // cache příkladových frází
  aiExamples: [{f, cs, w, wcs, pron}],  // AI věty (volitelné, viz SENTENCES.md)
  pronTried, pronTry,  // příznaky doplňování výslovnosti
  dir: { cs:{…}, fw:{…} }   // dva nezávislé směry (jednotka plánování)
}
```

### Stav směru (`dir.cs` / `dir.fw`) – to, s čím pracuje plánovač
```js
{
  m,            // míra naučení = interval do návratu, v SEKUNDÁCH (0 = neviděno)
  revAt,        // kdy naposledy zobrazeno (sek) → z toho dueAt a retrievabilita R
  lastReviewed, // kdy naposledy zobrazeno (ms, pro UI)
  buriedUntil,  // schováno do tohoto času (sourozenec)
  retired,      // „Naučeno" – mimo plán
  box,          // 1–4, odvozeno (schBox) jen pro UI/filtry
  strength, streak, history  // starší pole, ponechána
}
```
`m` v sekundách pokrývá plynule škálu sekundy → minuty → hodiny → dny → měsíce. Detaily výpočtu
(`dueAt`, `R`, růst/propad) jsou v [`ALGORITHM.md`](ALGORITHM.md).

### Nastavení (`settings`)
Výchozí hodnoty v `SETTINGS_DEFAULTS`. Aktivní posuvníky/přepínače: `workSet` (Pestrost rotace),
`retention` (Jak natvrdo to umět, 70–90 %), `funFont` (pestré písmo), `contNew` (plynulý přísun
nových slov), `sectionSort`, `sentOn` (věty při učení), `sentPct` (jak často věta, %). Ostatní pole jsou starší/rezervní.

---

## 5. Perzistence

Vše lokálně v prohlížeči (`localStorage`), klíče pod prefixem `slovicka_v1`:

| Klíč | Obsah |
|---|---|
| `slovicka_v1` | slova |
| `slovicka_v1_settings` | nastavení |
| `slovicka_v1_lang` | aktivní jazyk |
| `slovicka_v1_sections`, `_secsel` | sekce a jejich výběr |
| `slovicka_v1_nrev` | počítadlo zobrazení |
| `slovicka_v1_backup`, `_changed` | sledování stavu zálohy |
| `slovicka_v1_bkpend` | počet nových slov od poslední zálohy (automatická záloha po každém `settings.autoBkN`-tém) |
| `slovicka_v1_bkseq` | pořadí zálohy v rámci hodiny (`{h:"RRRRMMDD_HH", n}`) pro název `slov_RRRRMMDD_HH_NN.json` |

Navíc **IndexedDB** (`slovicka-fs`) drží handle souboru pro automatické ukládání (File System
Access API). Přenos mezi zařízeními: export/Sync JSON, nebo auto‑ukládání do sdíleného souboru.

---

## 6. Externí služby (vše volitelné, s fallbackem)

| Služba | K čemu | Fallback |
|---|---|---|
| `translate.googleapis.com` (`gtx`) | překlad v Překladači | bez překladu lze zadat ručně |
| Web Speech API (prohlížeč) | přehrání výslovnosti hlasem | tiše vynecháno |
| `api.dictionaryapi.dev` | IPA výslovnost + EN fráze | příznak, nezkouší dokola |
| `tatoeba.org` | příkladové fráze | spadne na dictionaryapi |
| `fonts.googleapis.com` | fonty pro pestré písmo | systémové písmo |

Základní učení funguje i offline / bez těchto služeb.

---

## 7. PWA a automatická aktualizace

- `manifest.webmanifest` + ikony → aplikace je **instalovatelná** (včetně Android Chrome).
- **Service worker `sw.js`** (registrovaný v `init`): strategie **network‑first** – když je
  online, vždy se načte čerstvá verze; offline se app otevře z cache. Cachuje jen app shell
  (`index.html`, ikony), překladové ani slovníkové API se neukládají. Při aktivaci smaže staré
  cache (`slovicka-shell-v1`).
- **Tichá aktualizace** (sekce *silent auto-update*): při startu se jednou za spuštění stáhne
  `./index.html` (no‑store), porovná se `APP_VER`, a při novější verzi se stránka znovu načte
  s `?u=<verze>` (obejde cache). Proto po pushnutí nové verze uživatelé dostanou aktualizaci
  bez ručního zásahu.
