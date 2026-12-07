## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | TODO (doplň skóre před opravou) | TODO (doplň skóre po opravě, min. 95) |
| WAVE (Errors a Contrast Errors) | TODO (např. 0 Errors, 4 Contrast Errors v dark mode) | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | TODO (např. fokus málo kontrastní, skip link necílil na tabindex) | Všechny odkazy dostupné přes Tab, viditelný fokus, bez pasti |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Bílé pozadí `.card` a nízký kontrast odkazů (`#6b2edb`) v tmavém režimu + nízký kontrast `:focus-visible` (`#e66aa0`) | Emulace DevTools (`prefers-color-scheme: dark`) a WAVE | `TODO_HASH_1` | 1.4.3, 1.4.11 |
| Chybějící atribut `lang="en"` u anglických nadpisů, odstavců a tabulky jazyků | Čtečka obrazovky (VoiceOver / NVDA) a ruční kontrola HTML | `TODO_HASH_2` | 3.1.2 |
| Klikací plocha odkazů v navigaci a v sekci Kontakt byla menší než 24×24 CSS px | DevTools (inspekce rozměrů prvků `<a>`) | `TODO_HASH_3` | 2.5.8 |
| Syntaktický překlep `- { ... }` v `@media (prefers-contrast: more)` a rozbitá kombinace s tmavým režimem | Validátor W3C CSS a emulace DevTools | `TODO_HASH_4` | 1.4.3, 1.4.11 |
| Nadpis `h2` sekce Projekty mimo `<section id="projekty">` a chybějící `tabindex="-1"` na `<main>` | Ruční kontrola struktury HTML a test klávesnicí | `TODO_HASH_5` | 1.3.1, 2.4.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí (`#19151c`), tmavé karty (`#29212e`), světlý text (`#f5eaf2`) a světle fialové odkazy (`#d8b4fe`) s vysokým kontrastem | Ano |
| prefers-contrast: more | Čistě bílé pozadí, černý text, silné 2px ohraničení karet, tučné podtržené odkazy, bez stínů (funguje i v kombinaci s `dark` jako černé pozadí a bílý/žlutý text) | Ano |
| prefers-reduced-motion: reduce | Animace `fadeIn` na kartách je potlačena a plynulé posouvání `scroll-behavior` je přepnuto na `auto` | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné neprůhledné pozadí (`var(--card-color)`) bez `backdrop-filter: blur` ve světlém i tmavém režimu | Ano |
| forced-colors: active | Stránka přebírá systémové barvy (`Canvas`, `CanvasText`, `LinkText`, `Highlight`), karty mají 2px rámeček a fokus má 3px obrys | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky (`img/legoFrog.webp`, `img/pokemonScanner.webp`, `img/musicPlayer.webp`, `img/trashFish.webp`) mají výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný předtočený zvukový ani obrazový záznam. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádný živý audio ani video přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické značky (`header`, `nav`, `main`, `section`, `article`, `figure`, `figcaption`, `footer`), správná hierarchie nadpisů `h1`–`h3` a tabulka s `caption` a hlavičkami `th` (`scope="col"` a `scope="row"`). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu pořadí (skip link, hlavička s navigací, O mně, Projekty, Dovednosti, Kontakt, patička). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Text ani pokyny na stránce nespoléhají pouze na tvar, barvu, velikost nebo vizuální polohu prvku. |
| 1.3.4 | Orientation | AA | Splněno | CSS neuzamyká orientaci obrazovky; obsah se přizpůsobí zobrazení na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce nejsou žádné formulářové prvky (`input`, `select`, `textarea`). |
| 1.4.1 | Use of Color | A | Splněno | Barva není jediným rozlišovacím znakem; všechny odkazy jsou podtržené (`text-decoration: underline`) a sekce jsou odděleny nadpisy a rámečky. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu i odkazů vůči pozadí přesahuje 4,5:1 ve světlém režimu (`#29202a` a `#5b21b6` na `#fff5f8`/`#ffffff`, poměr > 8,8:1) i v tmavém režimu (`#f5eaf2` a `#d8b4fe` na `#19151c`/`#29212e`, poměr > 8,7:1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma a rozestupů jsou v relativních jednotkách (`rem`, `em`); při zvětšení textu v prohlížeči na 200 % se žádný text neztrácí ani nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text na stránce je tvořen skutečným HTML textem, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Responzivní layout (CSS Grid/Flexbox, `max-width: 100%` u obrázků, `.table-wrapper`) funguje při šířce 320 CSS px (400% zoom) bez horizontálního scrollbaru a bez ztráty obsahu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení karet (`--border-color`), linky tabulky a indikátor fokusu (`:focus-visible` s `--focus-color`) mají kontrastní poměr alespoň 3:1 ve všech barevných režimech. |
| 1.4.12 | Text Spacing | AA | Splněno | Kontejnery nemají pevnou výšku ani `overflow: hidden`; při přepsání `line-height` (1.5), `letter-spacing` (0.12em), `word-spacing` (0.16em) a mezer odstavců (2em) nedochází k ořezu ani překryvu textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se při najetí myší ani při zaměření fokusem nezobrazuje žádný skrytý obsah (tooltipy ani vyskakovací okna). |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky (skip link, odkazy v navigaci a e-mailový odkaz) jsou nativní prvky `<a>` plně ovladatelné klávesnicí (`Tab`, `Shift+Tab`, `Enter`). |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka neobsahuje žádné modální okno ani skript, který by zablokoval fokus klávesnice; fokus projde celou stránkou tam i zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá žádné jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Jediná animace (`fadeIn` 0,6 s) se přehraje jednou při zobrazení karty a neběží opakovaně ani déle než 5 s; při `prefers-reduced-motion: reduce` je vypnuta. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Na stránce není žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku `<body>` je odkaz `<a class="skip-link" href="#obsah">Přejít na obsah</a>`, který při zaměření přeskočí navigaci přímo na `<main id="obsah" tabindex="-1">`. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný název v prvku `<title>Mariana Tumova – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá logickému pořadí v DOM: skip link → odkazy v navigaci (O mně, Projekty, Dovednosti, Kontakt) → e-mailový odkaz v kontaktu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Text každého odkazu jasně vyjadřuje jeho cíl („Přejít na obsah“, „O mně“, „Projekty“, „Dovednosti“, „Kontakt“, „tumovamariana@gmail.com“). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jedná se o jednostránkovou prezentaci, nikoli o web složený ze sady více samostatných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Všechny nadpisy (`h1`–`h3`), `caption` tabulky a hlavičky sloupců/řádků výstižně popisují příslušný obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo `:focus-visible` zobrazuje vysoce kontrastní obrys (`outline: 0.2rem solid var(--focus-color); outline-offset: 0.2rem`) u každého zaměřeného odkazu. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá lepivou (`position: sticky` / `fixed`) hlavičku ani překryvné lišty, které by zakryly prvek s fokusem; navíc je nastaveno `scroll-padding-top: 2rem`. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková ani složitá gesta ukazatelem. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy využívají standardní chování prohlížeče a aktivují se až při uvolnění ukazatele. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název všech odkazů odpovídá jejich viditelnému textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka se neovládá pohybem zařízení ani uživatele. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce nejsou žádné prvky ovládané přetažením (drag-and-drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají nastaveno `min-height: 2.75rem` a `min-width: 2.75rem` (44×44 CSS px) s mezerou `gap: 0.75rem` a ostatní odkazy mají `min-height: 24px`, čímž splňují minimum 24×24 CSS px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Hlavní jazyk stránky je deklarován atributem `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické texty (podtitulek, popisek obrázku, názvy a popisy projektů i tabulka jazyků) mají nastaven atribut `lang="en"`. |
| 3.2.1 | On Focus | A | Splněno | Zaměření žádného prvku fokusem nevyvolá přesměrování ani jinou neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupní ani ovládací prvky měnící nastavení. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří jediná stránka; položky navigace mají pevné pořadí. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy v navigaci a nadpisy jednotlivých sekcí používají jednotné a konzistentní pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje opakující se mechanismus nápovědy napříč sadou stránek. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář ani vstupní pole s hlášením chyb. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář se zpracováním chyb vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícekrokový proces se zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani autentizaci uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity výhradně standardní sémantické prvky HTML (`a`, `nav`, `main`, `table`, `th`, `td`), takže název, role i stav jsou správně předávány asistenčním technologiím. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se dynamicky nezobrazují žádné stavové zprávy bez přesunu fokusu. |