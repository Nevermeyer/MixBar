# Drink-Fotos

Die App zeigt pro Rezept ein Foto, wenn eins hinterlegt ist – sonst die gezeichnete Illustration aus `js/art.js`.
Die Illustration bleibt auch mit Foto als Platzhalter darunter liegen, bis das Bild geladen ist.

## Bildsprache (für alle Fotos gleich)

- **Hintergrund:** dunkle Bar, unscharfe warme Lichter (Bokeh), dunkler Holz- oder Steintresen
- **Licht:** warmes Seitenlicht von links, sanfte Reflexe am Glas, leichtes Kondenswasser bei kalten Drinks
- **Perspektive:** leicht von oben (ca. 15°), Drink mittig, Glas komplett im Bild inkl. Garnitur, etwas Luft nach oben
- **Format:** Hochformat **4:5**, mindestens 1200 × 1500 px; die Karten schneiden mittig auf 1:1 zu
- **Inhalt:** genau das Rezept – Glas, Eis, sichtbare Zutaten und Garnituren wie unten aufgelistet. Keine Hände, kein Text, keine Logos

## Einbinden

1. Bild nach `img/<rezept-id>.jpg` legen (oder WebP/AVIF). Für schnelle Karten zusätzlich kleine Varianten, z. B. `img/<id>-600.webp` und `img/<id>-1200.webp`.
2. In `data/recipes.json` beim Rezept eintragen:

```json
"image": "img/mojito.jpg",
"imageCredit": "Foto: Name / Quelle"
```

oder mit mehreren Größen:

```json
"image": { "src": "img/mojito-1200.webp", "srcset": "img/mojito-600.webp 600w, img/mojito-1200.webp 1200w", "sizes": "(min-width: 768px) 25vw, 50vw" },
"imageCredit": "Foto: Name / Quelle"
```

3. `VERSION` in `sw.js` hochzählen. Fotos werden beim ersten Anzeigen offline gespeichert.

**Quellen:** eigene Fotos (auch direkt in der App über „Eigenes Foto“ – bleibt dann nur auf dem Gerät), lizenzfreie Fotos (z. B. Unsplash, Bildnachweis in `imageCredit`) oder KI-generiert mit den Prompts unten. Bei Stockfotos darauf achten, dass Glas und Garnitur wirklich zum Rezept passen.

## Aktuelle Fotos & Bildnachweise

Alle Fotos liegen als WebP (960 × 1200, 4:5) in `img/` und werden mit der App offline gespeichert (Liste in `sw.js`).
Der Bildnachweis erscheint im Mix-Modus oben links im Foto. Alle Bilder sind zugeschnitten und verkleinert.
Lizenzen: [Pexels](https://www.pexels.com/license/), [Unsplash](https://unsplash.com/license), sonst wie angegeben.

| Rezept | Nachweis | Quelle | Lizenz | Hinweis |
|---|---|---|---|---|
| sarti-spritz | Jonas F / Pexels | https://www.pexels.com/photo/13020724/ | Pexels | Symbolfoto (roter Spritz mit Orange) |
| gin-tonic | MuseumNext, CC BY-SA 2.0 | https://commons.wikimedia.org/wiki/File:Gin_and_tonic_with_lemon.jpg | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | zugeschnitten; bearbeitete Datei steht ebenfalls unter CC BY-SA 2.0 |
| mojito | Unsplash | https://images.unsplash.com/photo-1513558161293-cdaf765ed2fd | Unsplash | – |
| passion-fruit-mojito | Shameel Mukkath / Pexels | https://www.pexels.com/photo/11009206/ | Pexels | – |
| espresso-martini | Sarah Stierch, CC0 | https://commons.wikimedia.org/wiki/File:Espresso_martini_-_November_2024_-_Sarah_Stierch.jpg | CC0 | – |
| ube-espresso-martini | Polina / Pexels, eingefärbt | https://www.pexels.com/photo/7282734/ | Pexels | Getränk violett eingefärbt |
| pina-colada | Shameel Mukkath / Pexels | https://www.pexels.com/photo/10986588/ | Pexels | – |
| ube-colada | Raúl Torres / Pexels, eingefärbt | https://www.pexels.com/photo/33221989/ | Pexels | Getränk violett eingefärbt |
| white-russian | Buse Doğa Ay / Pexels | https://www.pexels.com/photo/6328977/ | Pexels | Symbolfoto (Kaffee mit Sahne auf Eis) |
| ube-white-russian | Wojtek Pacześ / Pexels, eingefärbt | https://www.pexels.com/photo/17516403/ | Pexels | Getränk violett eingefärbt |
| aperol-spritz | Unsplash | https://images.unsplash.com/photo-1560512823-829485b8bf24 | Unsplash | – |
| spicy-margarita | Unsplash | https://images.unsplash.com/photo-1541546006121-5c3bc5e8c7b9 | Unsplash | Symbolfoto (Margarita-Stil im Tumbler, ohne Salzrand) |
| paloma | Erich Wagner, CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:Paloma_Cocktail2.jpg | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) | zugeschnitten; bearbeitete Datei steht ebenfalls unter CC BY-SA 4.0 |

## Shot-Liste & Prompts

Abgeleitet aus den Rezeptdaten (`art`, `glass`, `garnish`). Ändert sich ein Rezept, diese Liste mit anpassen.

### Sarti Spritz (`img/sarti-spritz.jpg`)

- **Muss sichtbar sein:** Weinglas, klare Eiswürfel, klar mit feinen Kohlensäureperlen, Orangenscheibe zwischen Eis und Glaswand
- **Garnitur laut Rezept:** Orangen- oder Grapefruitscheibe
- **Prompt:** Professionelles Cocktail-Foto: Sarti Spritz im Weinglas, klar mit feinen Kohlensäureperlen, klare Eiswürfel, Orangenscheibe zwischen Eis und Glaswand. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Gin Tonic (`img/gin-tonic.jpg`)

- **Muss sichtbar sein:** Copa-/Ballonglas, klare Eiswürfel, klar mit feinen Kohlensäureperlen, lange Zitronenzeste über den Rand, Wacholderbeeren auf der Oberfläche
- **Garnitur laut Rezept:** Passend zum Gin
- **Prompt:** Professionelles Cocktail-Foto: Gin Tonic im Copa-/Ballonglas, klar mit feinen Kohlensäureperlen, klare Eiswürfel, lange Zitronenzeste über den Rand, Wacholderbeeren auf der Oberfläche. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Mojito (`img/mojito.jpg`)

- **Muss sichtbar sein:** Highball-Glas, Crushed Ice, klar mit feinen Kohlensäureperlen, gemuddelte Limettenstücke, Minzblätter im Eis, frischer Minzzweig, Limettenrad am Rand, schwarzer Strohhalm
- **Garnitur laut Rezept:** Minzzweig & Limettenrad
- **Prompt:** Professionelles Cocktail-Foto: Mojito im Highball-Glas, klar mit feinen Kohlensäureperlen, Crushed Ice, gemuddelte Limettenstücke, Minzblätter im Eis, frischer Minzzweig, Limettenrad am Rand, schwarzer Strohhalm. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Passion Fruit Mojito (`img/passion-fruit-mojito.jpg`)

- **Muss sichtbar sein:** Highball-Glas, Crushed Ice, klar mit feinen Kohlensäureperlen, Maracujakerne im Drink, Minzblätter im Eis, gemuddelte Limettenstücke, halbe Maracuja mit Schnittfläche nach oben, frischer Minzzweig, schwarzer Strohhalm
- **Garnitur laut Rezept:** Halbe Maracuja & Minzzweig
- **Prompt:** Professionelles Cocktail-Foto: Passion Fruit Mojito im Highball-Glas, klar mit feinen Kohlensäureperlen, Crushed Ice, Maracujakerne im Drink, Minzblätter im Eis, gemuddelte Limettenstücke, halbe Maracuja mit Schnittfläche nach oben, frischer Minzzweig, schwarzer Strohhalm. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Espresso Martini (`img/espresso-martini.jpg`)

- **Muss sichtbar sein:** Martini-Glas, ohne Eis, dichte, feinporige Schaumkrone, drei Kaffeebohnen mittig auf dem Schaum
- **Garnitur laut Rezept:** 3 Kaffeebohnen
- **Prompt:** Professionelles Cocktail-Foto: Espresso Martini im Martini-Glas, dichte, feinporige Schaumkrone, ohne Eis, drei Kaffeebohnen mittig auf dem Schaum. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Ube Espresso Martini (`img/ube-espresso-martini.jpg`)

- **Muss sichtbar sein:** Coupette, ohne Eis, dichte, feinporige Schaumkrone, drei Kaffeebohnen mittig auf dem Schaum
- **Garnitur laut Rezept:** 3 Kaffeebohnen
- **Prompt:** Professionelles Cocktail-Foto: Ube Espresso Martini im Coupette, dichte, feinporige Schaumkrone, ohne Eis, drei Kaffeebohnen mittig auf dem Schaum. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Piña Colada (`img/pina-colada.jpg`)

- **Muss sichtbar sein:** Hurricane-Glas, Crushed Ice, cremig und undurchsichtig, Ananasspalte am Rand, Cocktailkirsche, schwarzer Strohhalm
- **Garnitur laut Rezept:** Ananasstück & Cocktailkirsche
- **Prompt:** Professionelles Cocktail-Foto: Piña Colada im Hurricane-Glas, cremig und undurchsichtig, Crushed Ice, Ananasspalte am Rand, Cocktailkirsche, schwarzer Strohhalm. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Ube Colada (`img/ube-colada.jpg`)

- **Muss sichtbar sein:** Hurricane-Glas, Crushed Ice, cremig und undurchsichtig, Ananasspalte am Rand, schwarzer Strohhalm
- **Garnitur laut Rezept:** Ananasstück
- **Prompt:** Professionelles Cocktail-Foto: Ube Colada im Hurricane-Glas, cremig und undurchsichtig, Crushed Ice, Ananasspalte am Rand, schwarzer Strohhalm. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### White Russian (`img/white-russian.jpg`)

- **Muss sichtbar sein:** Tumbler, klare Eiswürfel, weiche Sahneschicht oben, die in Schlieren nach unten läuft
- **Garnitur laut Rezept:** Keine
- **Prompt:** Professionelles Cocktail-Foto: White Russian im Tumbler, weiche Sahneschicht oben, die in Schlieren nach unten läuft, klare Eiswürfel. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.

### Ube White Russian (`img/ube-white-russian.jpg`)

- **Muss sichtbar sein:** Tumbler, klare Eiswürfel, weiche Sahneschicht oben, die in Schlieren nach unten läuft
- **Garnitur laut Rezept:** Keine
- **Prompt:** Professionelles Cocktail-Foto: Ube White Russian im Tumbler, weiche Sahneschicht oben, die in Schlieren nach unten läuft, klare Eiswürfel. Dunkle Bar im Hintergrund mit unscharfen warmen Lichtern, dunkler Holztresen, warmes Seitenlicht von links, leichtes Kondenswasser am Glas, Blick leicht von oben (ca. 15°), Drink mittig, Hochformat 4:5, fotorealistisch, kein Text, keine Hände, keine Markenlogos.
