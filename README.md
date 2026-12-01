# Osobní stránka – Jan Kopáč

Moje osobní stránka do školy. Je na ní něco o mně, moje projekty (hra v Javě, první webová stránka a hra v Robloxu), tabulka dovedností a kontakt. Je udělaná jen v HTML a CSS a splňuje WCAG 2.2 na úrovni AA. Stránka se přizpůsobí tomu, co má uživatel nastavené v systému (tmavý režim, vyšší kontrast, omezení pohybu a průhlednosti, vynucené barvy).

**Nasazená verze:** https://honzza11.github.io/osobni-stranka/

Stránka se nasazuje automaticky přes GitHub Actions po každém pushi do větve `main`.

## Struktura

- `index.html` – obsah stránky
- `css/style.css` – styly a media rules
- `img/` – obrázky (animované GIFy a jejich statické verze v PNG)
- `ACCESSIBILITY.md` – zpráva o přístupnosti (kritéria WCAG 2.2, nálezy a jejich opravy)
- `.github/workflows/pages.yml` – nasazení na GitHub Pages

## Přístupnost

- Lighthouse Accessibility: 100
- WAVE: 0 chyb a 0 chyb kontrastu
- celou stránku jde ovládat klávesnicí a animace jdou skrýt
- podrobnosti jsou v [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| Šířka okna (`min-width`) | Základ je pro mobil a od 40em, 60em a 80em se navigace přeskupí do řádku a projekty do více sloupců, aby stránka dobře vypadala na každém displeji bez vodorovného posouvání. |
| Tmavý režim (`prefers-color-scheme`) | Když má uživatel v systému tmavý režim, přepíšou se barevné proměnné v `:root` na tmavé a díky `color-scheme` ztmavnou i posuvníky, aby stránka v noci neoslňovala a text měl pořád dostatečný kontrast. |
| Vyšší kontrast (`prefers-contrast`) | Text má kontrast aspoň 7:1 (úroveň AAA), okraje jsou silnější, odkazy výrazně podtržené a z hlavičky zmizí přechod, aby stránku dobře přečetli i lidé se slabším zrakem. |
| Omezený pohyb (`prefers-reduced-motion`) | Vypne se vyjíždění karet, posun odkazů v navigaci při najetí myší i plynulé rolování a místo animovaných GIFů se ukážou statické obrázky, protože pohyb může lidem s poruchou rovnováhy způsobit nevolnost. |
| Průhlednost (`prefers-reduced-transparency`) | Poloprůhledné pozadí karet a odkazů se nahradí plnou barvou a zmizí rozostření `backdrop-filter`, protože průhledné vrstvy můžou zhoršit čitelnost textu. |
| Vynucené barvy (`forced-colors`) | V režimu vysokého kontrastu ve Windows zmizí stíny, takže karty, odkazy v navigaci i fokus dostanou okraj a obrys v systémových barvách (`CanvasText`, `LinkText`, `Highlight`), aby byly pořád vidět. |
| Kombinace (`prefers-color-scheme: dark` and `prefers-contrast: more`) | Při tmavém režimu a vyšším kontrastu zároveň je pozadí čistě černé a text bílý, protože jinak by vyšší kontrast přepnul stránku zpátky do světlých barev. |
