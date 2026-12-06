# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 45 95 96 91 | 100 100 100 91 |
| WAVE (Errors a Contrast Errors) | 9,4 | 10 |
| Test klávesnicí | prošel | prošel |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Například: odkaz „Více“ bez popisu | WAVE | `a1b2c3d` | 2.4.4 |
| Moc velké obrázky | Lighthouse | `f11d39e` | 1.4.5 |
| Málo kontrastní barva | Lighthouse | `337af17` | 1.4.3 |
| Chybějící profilový obrázek | Lighthouse | `043e513` | - |
| Malý kontrast skip-link tlačítka | WAVE | `291011e` | 1.4.5 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Přepnutí do tmavých barev jak pozadí tak i karty | Ano |
| prefers-contrast: more | Černobílý kontrast, podtržené odkazy, tlusté rámečky, bez přechodů/obrázků | Ano |
| prefers-reduced-motion: reduce | Karta se neposouvá, vypnuté přechody a plynulé rolování | Ano |
| prefers-reduced-transparency: reduce | Zrušené rozostření a plná neprůhledná barva karet | Ano |
| forced-colors: active | Systémové barvy, zvýraznění při hover/focus, tlusté okraje, bez stínů | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Významové obrázky mají alternativní texty v `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé audio ani video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Používá správné landmarky, nadpisy, `caption` a `scope` tabulky. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML je smysluplné; CSS mění jen rozvržení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Informace nepoužívají pouze barvu, tvar ani umístění. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje v různých orientacích a velikostech displeje. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní formulářová pole. |
| 1.4.1 | Use of Color | A | Splněno | Informace jsou dostupné také textem a strukturou, ne pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka automaticky nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Barevné kombinace splňují kontrastní požadavky; WAVE nenalezl chyby. |
| 1.4.4 | Resize Text | AA | Splněno | Rozměry používají jednotky `rem` a `em`, obsah je responsivní. |
| 1.4.5 | Images of Text | AA | Splněno | Text není vložen do obrázku; používané obrázky jsou fotografie. |
| 1.4.10 | Reflow | AA | Splněno | Obsah se přizpůsobuje mobilním i desktopovým šířkám. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení, odkazy a zaměření mají dostatečný kontrast. |
| 1.4.12 | Text Spacing | AA | Splněno | Relativní řádkování a `overflow-wrap` zachovávají čitelnost textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje doplňkový obsah po najetí ani při zaměření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy a skip-link lze ovládat klávesami Tab a Enter; test klávesnicí prošel. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka nemá vlastní widgety ani modální prvky; fokus lze kdykoli přesunout. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá zkratky aktivované jednotlivými znaky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časovače ani časově omezené úlohy. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka nemá blikající, pohybující se ani automaticky skryvaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající ani výrazné změny světla. |
| 2.4.1 | Bypass Blocks | A | Splněno | Skip-link umožňuje přejít přímo na `main` s obsahem. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má popisný `<title>Vít Frolík – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí zaměření sleduje vizuální pořadí: skip-link, navigace, odkaz e-mail. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty a popisky všech odkazů jasně určují cílovou sekci nebo akci. |
| 2.4.5 | Multiple Ways | AA | Splněno | Obsah lze najít přes hlavní navigaci i přímo přes nadpisy a kotvy sekcí. |
| 2.4.6 | Headings and Labels | AA | Splněno | Sekce mají srozumitelné nadpisy a navigační odkazy odpovídají jejich cílům. |
| 2.4.7 | Focus Visible | AA | Splněno | Odkazy mají výrazný obrys při `:focus-visible`; skip-link se po zaměření zobrazí. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Zaměření není zakryté pevnou ani lepicí vrstvou; obrys je zřetelný. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nepoužívá vícedotykové ani složité pohybové gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Akce odkazů se spouští jejich standardním kliknutím; není potřeba gesto typu stisk a táhnutí. |
| 2.5.3 | Label in Name | A | Nevztahuje se | Stránka nemá ovládací prvky s názvem a popiskem odděleným od viditelného textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nepoužívá pohyb zařízení ani gestu aktivované pohybem. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkce vyžadující tažení. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy mají odsazení `8px 12px` a dostatečné mezery; výjimečně malé cíle stránka nemá. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek `<html>` má atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Cizí názvy projektů a technologií jsou součástí českého textu a nemění jazyk celé stránky. |
| 3.2.1 | On Focus | A | Splněno | Získání fokusu pouze zvýrazní prvek nebo zobrazí skip-link; nepřesměrovává ani nemění obsah. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní formulářová pole ani ovládací prvky měnící kontext. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace je na stránce jediná a její pořadí i názvy sekcí se nemění. |
| 3.2.4 | Consistent Identification | AA | Splněno | Sekce a jejich kotvy jsou označeny stejně v navigaci i nadpisech. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nenabízí mechanismy nápovědy ani kontaktní formulář. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formuláře ani uživatelský vstup, u kterého by vznikaly validační chyby. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje vstupní pole ani operace vyžadující uživatelské zadání. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neprovádí vstupní kontrolu ani neidentifikuje chyby uživatelského zadání. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nemá právní, finanční ani datové operace. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje vícestupňové formuláře ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlášení ani autentizační úlohu. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Native prvky `nav`, `main`, `section`, `table`, odkazy a obrázky mají správný název a význam; vlastní ovládací prvky stránky chybí. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neaktualizuje stav dynamicky a nevytváří stavové zprávy. |
