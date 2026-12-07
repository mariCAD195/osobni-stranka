# Mariana Tumova – osobní stránka

Jednostránkový osobní portfoliový web, přístupnost podle standardu WCAG 2.2 na úrovni AA.

## Nasazená verze

Web je publikován přes GitHub Pages na adrese:  
**[https://maricad195.github.io/osobni-stranka/](https://maricad195.github.io/osobni-stranka/)**

Podrobný audit přístupnosti podle všech 55 kritérií WCAG 2.2 úrovně A a AA je zdokumentován v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Media rules

Stránka reaguje na uživatelská nastavení přístupnosti v operačním systému a prohlížeči i na velikost obrazovky:

| Pravidlo (`@media`) | Co na stránce mění |
| --- | --- |
| `prefers-color-scheme: dark` | Přepne stránku do tmavého režimu (tmavé pozadí `#19151c`, karty `#29212e`, světlý text `#f5eaf2` a světle fialové odkazy `#d8b4fe`) se zachováním kontrastu min. 4,5:1. |
| `prefers-contrast: more` | Aktivuje režim vysokého kontrastu – čistě bílé pozadí, černý text, silné 2px rámečky karet, tučné podtržené odkazy a odstranění stínů (v kombinaci s `dark` používá černé pozadí a bílý/žlutý text). |
| `prefers-reduced-motion: reduce` | Vypne plynulé posouvání (`scroll-behavior: auto`) a potlačí animaci `fadeIn` i barevné přechody prvků. |
| `prefers-reduced-transparency: reduce` | Odstraní průhlednost karet a efekt rozmazání (`backdrop-filter: none`) a nahradí je plnou neprůhlednou barvou pozadí. |
| `forced-colors: active` | Přizpůsobí stránku systémovému režimu vynucených barev pomocí systémových klíčových slov (`Canvas`, `CanvasText`, `LinkText`, `Highlight`) a zvýrazní rámečky i obrys fokusu. |
| `min-width: 40em` / `60em` / `80em` | Responzivně mění navigaci ze svislého seznamu na vodorovný řádek a mřížku projektů z 1 sloupce (mobil) na 2 sloupce (tablet) a 3 sloupce (desktop). |