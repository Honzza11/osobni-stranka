# Zpráva o přístupnosti

Testoval jsem stránku `index.html` v Chrome (světlé i tmavé schéma, šířka 320 px až 1400 px).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | neměřeno (Lighthouse jsem spustil až po opravách) | 100 (mobil) |
| WAVE (Errors a Contrast Errors) | neměřeno (WAVE jsem spustil až po opravách) | 0 Errors, 0 Contrast Errors (AIM skóre 10/10) |
| axe-core 4.10 (WCAG 2.2 A a AA) | 0 chyb, 6× „nelze určit“ kontrast v hlavičce kvůli přechodu (ručně spočítáno 6,6:1) | 0 chyb |
| Test klávesnicí | vše ovladatelné, ale animované GIFy nešlo zastavit | 10 prvků (skip link, 4 odkazy v navigaci, 4 přepínače animací, e-mail), fokus je vždy vidět, nikde neuvíznu |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Animované GIFy se pořád opakují a nejdou zastavit ani skrýt | ruční kontrola, pohyb trvá déle než 5 s | `f9aec84` | 2.2.2 |
| Anglické názvy (Kill The Pyre, Fly or die!, Deadlock) by čtečka přečetla česky | ruční kontrola jazyka textu | `bf84104` | 3.1.2 |
| Fotka v sekci O mně měla prázdný `alt=""` a ostatní obrázky nic neříkající alt („Kafe“, „Penize“) | ruční kontrola atributů alt | `bed0028` | 1.1.1 |
| V tabulce dovedností byl řádek „Spolehlivost“ v `<thead>` a hlavička neměla sloupce | ruční kontrola struktury tabulky | `1769a19` | 1.3.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | tmavé pozadí, světlý text (13,7:1), modré odkazy (8,0:1), tmavé posuvníky | Ano |
| prefers-contrast: more | černý text na bílé (21:1), silnější okraje, podtržené odkazy, hlavička bez přechodu; s tmavým režimem černé pozadí a bílý text | Ano |
| prefers-reduced-motion: reduce | karty bez animace, odkazy bez posunu, rolování bez plynulosti, místo GIFů statické obrázky | Ano |
| prefers-reduced-transparency: reduce | karty mají plnou barvu a žádné rozostření | Ano |
| forced-colors: active | karty a odkazy v navigaci mají okraj v systémových barvách, fokus je obrys `Highlight` | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | všechny obrázky mají výstižný alt, přepínače animací mají text |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | `header`, `nav`, `main`, `section`, `article`, `footer`, nadpisy h1–h3, tabulka s `caption` a `th scope`, navigace jako seznam |
| 1.3.2 | Meaningful Sequence | A | Splněno | pořadí v HTML odpovídá tomu, jak je obsah vidět, grid pořadí nemění |
| 1.3.3 | Sensory Characteristics | A | Splněno | žádné pokyny podle tvaru, barvy nebo polohy |
| 1.3.4 | Orientation | AA | Splněno | stránka funguje na výšku i na šířku, orientace není zamčená |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | stránka nemá formulář |
| 1.4.1 | Use of Color | A | Splněno | odkazy jsou podtržené, nepoznávají se jen podle barvy |
| 1.4.2 | Audio Control | A | Nevztahuje se | na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | text 16,6:1 (světlé) a 13,7:1 (tmavé), odkazy 7,1:1 a 8,0:1, hlavička aspoň 6,6:1 |
| 1.4.4 | Resize Text | AA | Splněno | písmo v `rem`, při přiblížení na 200 % nic nechybí |
| 1.4.5 | Images of Text | AA | Splněno | všechen text je text, obrázky text neobsahují (jen malý podpis autora v GIFu s kávou) |
| 1.4.10 | Reflow | AA | Splněno | na šířce 320 px a při 400 % bez vodorovného posuvníku |
| 1.4.11 | Non-text Contrast | AA | Splněno | bílé okraje odkazů v navigaci na modré (aspoň 6,6:1), obrys fokusu 5,8:1 |
| 1.4.12 | Text Spacing | AA | Splněno | test s `line-height` 1.5, `letter-spacing` 0.12em, `word-spacing` 0.16em: nic se neořízlo ani nepřekrylo |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | při najetí se neobjevuje žádný další obsah, jen se změní barva |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | všechny odkazy a přepínače animací jdou ovládat klávesami Tab a Enter |
| 2.1.2 | No Keyboard Trap | A | Splněno | z posledního prvku jde fokus dál, nikde neuvíznu |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | stránka nemá klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | nic není časově omezené |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | GIFy jde skrýt přepínačem, při omezeném pohybu se ukáže statický obrázek, animace karet trvá jen 0,6 s |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | nic nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | skip link „Přejít na obsah“ a oblasti `header`, `nav`, `main` |
| 2.4.2 | Page Titled | A | Splněno | titulek „Jan Kopáč – osobní stránka“ |
| 2.4.3 | Focus Order | A | Splněno | fokus jde shora dolů ve stejném pořadí jako obsah |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | odkazy říkají, kam vedou (O mně, Projekty, e-mailová adresa) |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | web má jen jednu stránku |
| 2.4.6 | Headings and Labels | AA | Splněno | nadpisy popisují obsah sekcí |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` s obrysem 3px |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | hlavička není lepivá (`sticky`), nic nezakrývá zaostřený prvek |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | nic se neovládá gesty |
| 2.5.2 | Pointer Cancellation | A | Splněno | odkazy a přepínače se spustí až po puštění tlačítka myši (výchozí chování) |
| 2.5.3 | Label in Name | A | Splněno | přístupný název je stejný jako viditelný text, nepoužívám `aria-label` |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | nic se nepřetahuje |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | odkazy v navigaci a přepínače animací mají výšku 44 px (`min-height: 2.75rem`), e-mail je odkaz v textu (výjimka) |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | anglické názvy mají `<span lang="en">` |
| 3.2.1 | On Focus | A | Splněno | zaostření nic nespustí ani nezmění |
| 3.2.2 | On Input | A | Nevztahuje se | stránka nemá formulářová pole |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | web má jen jednu stránku |
| 3.2.4 | Consistent Identification | AA | Splněno | všechny přepínače animací se jmenují stejně |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | stránka nemá nápovědu a je jen jedna |
| 3.3.1 | Error Identification | A | Nevztahuje se | stránka nemá formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | stránka nemá formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | stránka nemá formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | stránka nic neodesílá |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | stránka nemá formulář |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | stránka nemá přihlašování |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | jen nativní prvky (`a`, `details`, `summary`), čtečka hlásí rozbaleno/sbaleno |
| 4.1.3 | Status Messages | AA | Nevztahuje se | na stránce se nic samo nemění |
