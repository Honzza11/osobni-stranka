# Osobní stránka – Jan Kopáč

Moje osobní stránka do školy. Je udělaná v HTML a CSS a snažím se, aby byla přístupná podle WCAG 2.2 (úroveň AA).

Nasazená verze: *doplním po nasazení na GitHub Pages*

## Struktura

- `index.html` – obsah stránky
- `css/style.css` – styly
- `img/` – obrázky
- `ACCESSIBILITY.md` – zpráva o přístupnosti

## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| Šířka okna (`min-width`) | Základ je pro mobil a od 40em, 60em a 80em se navigace přeskupí do řádku a projekty do více sloupců, aby stránka dobře vypadala na každém displeji bez vodorovného posouvání. |
| Tmavý režim (`prefers-color-scheme`) | Když má uživatel v systému tmavý režim, přepíšou se barevné proměnné v `:root` na tmavé a díky `color-scheme` ztmavnou i posuvníky, aby stránka v noci neoslňovala a text měl pořád dostatečný kontrast. |
| Vyšší kontrast (`prefers-contrast`) | Text má kontrast aspoň 7:1 (úroveň AAA), okraje jsou silnější, odkazy výrazně podtržené a z hlavičky zmizí přechod, aby stránku dobře přečetli i lidé se slabším zrakem. |
| Omezený pohyb (`prefers-reduced-motion`) | Vypne se vyjíždění karet, posun odkazů v navigaci při najetí myší i plynulé rolování, protože pohyb může lidem s poruchou rovnováhy způsobit nevolnost. |
| Průhlednost (`prefers-reduced-transparency`) | Poloprůhledné pozadí karet a odkazů se nahradí plnou barvou a zmizí rozostření `backdrop-filter`, protože průhledné vrstvy můžou zhoršit čitelnost textu. |
| Vynucené barvy (`forced-colors`) | V režimu vysokého kontrastu ve Windows zmizí stíny, takže karty, odkazy v navigaci i fokus dostanou okraj a obrys v systémových barvách (`CanvasText`, `LinkText`, `Highlight`), aby byly pořád vidět. |
| Kombinace (`prefers-color-scheme: dark` and `prefers-contrast: more`) | Při tmavém režimu a vyšším kontrastu zároveň je pozadí čistě černé a text bílý, protože jinak by vyšší kontrast přepnul stránku zpátky do světlých barev. |
