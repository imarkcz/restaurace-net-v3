# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Co tento projekt je

**Variant C** webu pro Restaurant NET v Uherském Hradišti — třetí alternativní design vedle A (editorial luxury) a B (Feliciano photo-driven hospitality). Klient si vybírá ze tří variant.

- **Inspirace:** Giorgio's Bakery (Colorlib) — tmavý chalkboard background s teplým warm-dim tónem, scattered organic dekorace (klasy pšenice, herb listy, grain dots), gold akcenty
- **Obsah:** Identický s variantami A a B — adresa Jindřícha Průchy 310, telefon +420 572 552 597
- **Repo:** vlastní GitHub (oddělené od `restaurace-net` a `restaurace-net-v2`)
- **Produkce:** vlastní Vercel deploy (net2026-v3.vercel.app)

## Tech stack

Stejný jako v1 — čisté HTML + CSS + vanilla JS. Žádné frameworky.

| Soubor | Účel |
|---|---|
| `index.html` | Celá stránka, ~890 řádků, struktura identická s v1 (sekce, ID, třídy) |
| `style.css` | Tmavý chalkboard motiv, scattered SVG dekorace, gold akcenty |
| `images/hero.mp4` + `hero.webm` | Hero video (sdílí s v1, v2) |
| `images/salonek.webp` + `vstup.webp` | Statické fotky |

## Příkazy

```bash
# Lokální dev
python -m http.server 8082
# → http://localhost:8082 (port 8082 — v1 běží na 8080, v2 na 8081)

# Deploy
git add . && git commit -m "..." && git push
```

## Design systém — odlišnosti od v1 a v2

**Tmavé pozadí s rozsypanými dekoracemi** je definující prvek.

### Barvy
```css
--bg:        #1C1813    /* warm-dim base (ne čerň, ne #000) */
--bg-2:      #2A2218    /* hlubší warm-brown pro alternaci */
--bg-3:      #15110D    /* nejhlubší — footer */
--gold:      #D4B273    /* zesvětleno z C8A86E pro WCAG-AA na dark */
--gold-warm: #E6CC8C
--text:      #ECE3D0    /* cream místo tmavého */
--hairline:  rgba(212, 178, 115, .22)   /* gold borders */
```

### Typografie
Stejně jako v1: **Cormorant Garamond** display + italic, **Source Sans 3** body.

### Scattered SVG dekorace
Definované jako CSS proměnné `--deco-grain`, `--deco-flour`, `--deco-wheat`, `--deco-herb`. Aplikované přes pseudoelementy `::before/::after` na konkrétních sekcích (denní menu, oslavy, jídelní lístek, o nás). Pozor — **na hero se nepoužívají**, vypadalo to jako vada monitoru přes video.

### Chalk-grain texture overlay
`body::after` přidává jemný film-grain noise (opacity 0.22, mix-blend-mode overlay) — paper / chalkboard feel přes celou plochu.

## Struktura — identická s v1

Všechny ID a třídy v HTML jsou totožné s v1, takže inline JavaScript (nav scroll, taby týdenního menu, IntersectionObserver scroll-reveal, scroll-spy, smooth scroll) funguje beze změny.

1. Nav — fixed, transparent → tmavá při scrollu
2. Hero — video, headline italic gold, CTA buttons, trust strip
3. Denní menu — 5 tabů (St/Čt/Pá/So/Ne), tmavá karta
4. Pro koho — 3 tmavé semi-transparent karty
5. Salónek — 2-col s tmavou fotkou a formulářem
6. Jídelní lístek — 2-col grid s italic dish names, dotted leaders k cenám
7. Recenze — 3 tmavé karty s gold quote markem
8. O nás — 2-col, stat counters v gold
9. Kontakt — CTA buttons, dark inverted mapa
10. Footer — 3-col tmavý

## TODO před produkcí (stejné jako v1)

- [ ] Vlastní GitHub repo `imarkcz/restaurace-net-v3`
- [ ] Vercel deploy net2026-v3.vercel.app
- [ ] Real fotky personálu/jídla
- [ ] Real Google recenze
- [ ] Formulář napojit na backend
- [ ] Placeholder hodnoty v O nás (rok otevření, počet členů týmu)
- [ ] Menicka.cz scraping

## Vztah k variantám A a B

Tři varianty žijí paralelně. Klient si vybere jednu, ostatní se archivují (ne mažou — historie).

| Varianta | Archetyp | Repo | URL |
|---|---|---|---|
| A (v1) | Editorial Luxury — světlé cream/burgundy | imarkcz/restaurace-net | net2026.vercel.app |
| B (v2) | Hospitality / Photography-Driven | imarkcz/restaurace-net-v2 | net2026-v2.vercel.app |
| C (v3) | Chalkboard Bistro — tmavý warm-dim | imarkcz/restaurace-net-v3 | net2026-v3.vercel.app |
