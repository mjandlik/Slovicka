# Slovíčka

Webová aplikace na učení cizích slovíček metodou **spaced repetition** (rozložené opakování).
Jeden samostatný soubor `index.html`, bez buildu a bez závislostí, hostovaný na GitHub Pages.

**Živá aplikace:** https://mjandlik.github.io/Slovicka/

---

## Co to umí

- **Učení kartičkami** se dvěma tlačítky **Vím / Nevím** – jen říkáš, jestli slovo víš teď.
  „Jak dobře to umíš" si appka dopočítá sama z toho, jak ti to jde v čase.
- **Časový plánovač „míra naučení"** – každé slovo má interval `m` (v sekundách), který roste
  při Vím a padá při Nevím; appka podle něj rozhoduje, kdy se slovo vrátí. Dvě oddělené fronty
  (učení / opakování), pracovní sada a řízený přísun nových slov. Podrobně v
  [`docs/ALGORITHM.md`](docs/ALGORITHM.md).
- **Dva nezávislé směry** na slovo: česky → cizí a cizí → česky, každý s vlastní učící křivkou.
- **5 jazyků:** angličtina, němčina, španělština, italština, řečtina.
- **Překladač** (Google Translate `gtx`) pro rychlé přidávání slov, s ukládáním do sekcí/unitů.
- **Výslovnost:** přehrání hlasem (Web Speech API) a automatické doplňování IPA z anglického
  slovníku (dictionaryapi.dev), bez AI.
- **Příkladové fráze** k cizím slovům (Tatoeba → dictionaryapi), cache + líné dohledání.
- **Pestré písmo** při učení (náhodný font / velikost / barva) pro lepší zapamatování.
- **Zálohy a synchronizace** přes JSON soubor (obousměrný merge). Po každém 5. novém slovíčku
  (nastavitelné) a při startu appky (jen při změně) se záloha **sama stáhne** do Stažené (`slov_RRRRMMDD_HH_NN.json`). Na počítači navíc
  **automatické ukládání** do pevného souboru přes File System Access API.
- **PWA** – instalovatelná na mobil, běží i jako „appka".

---

## Jak používat

1. Otevři **https://mjandlik.github.io/Slovicka/** v prohlížeči.
2. Na mobilu (Chrome/Safari) můžeš přes nabídku prohlížeče zvolit **Přidat na plochu** – appka
   se chová jako nainstalovaná.
3. Nová slova přidáš v záložce **Překladač**, učíš se v záložce **Učení**.

Data se ukládají lokálně v prohlížeči (localStorage). Pro přenos mezi zařízeními slouží
**Záloha / Sync** (JSON) nebo **auto‑ukládání** do souboru.

---

## Vývoj a nasazení

Aplikace je **jeden soubor** `index.html` (HTML + CSS + JS pohromadě). Není potřeba žádný build
ani balíčkovač.

- **Lokální náhled:** stačí `index.html` otevřít v prohlížeči (některé funkce, např. výslovnost
  nebo překlad, vyžadují připojení k internetu).
- **Nasazení:** push do větve `main` → GitHub Pages aplikaci automaticky znovu nasadí.
- **Verzování:** konstanta `APP_VER` v `index.html` (a stejný text ve `<span id="verTag">`)
  se zvyšuje při každé změně. Běžící aplikace se po vydání nové verze **sama tiše aktualizuje**
  (porovná `APP_VER` proti `./index.html` a při změně se znovu načte).

Historie verzí: [`CHANGELOG.md`](CHANGELOG.md).

---

## Struktura repozitáře

```
index.html               aplikace (vše v jednom souboru)
sw.js                    service worker (offline cache, network-first)
manifest.webmanifest     PWA manifest
icon-192.png             ikony aplikace
icon-512.png
apple-touch-icon.png
README.md                tento soubor
CHANGELOG.md             historie verzí
docs/
  ALGORITHM.md           specifikace plánovače (spaced repetition)
  ARCHITECTURE.md        stavba aplikace, moduly, datový model, perzistence
  TESTING.md             regresní testovací specifikace plánovače
  SENTENCES.md           AI věty ke slovíčkům – generování a formát souboru
```

---

## Technologie

Čistý HTML / CSS / JavaScript, bez frameworku a bez závislostí. Volitelně využívá veřejná API
(Google Translate `gtx`, Web Speech API, dictionaryapi.dev, Tatoeba, Google Fonts) – všechna
s elegantním fallbackem, takže základní učení funguje i bez nich.
