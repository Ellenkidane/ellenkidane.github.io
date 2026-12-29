# Bärskogen

Tre små mobilspel på svenska i en och samma app: **Bärmatch**, **Ormen** och **Gun Shot**.

Spela: https://ellenkidane.github.io/barskogen/

## Så spelar man

### Bärmatch (matcha tre)
- Svep ett bär åt sidan, eller tryck på två grannar, så att de byter plats.
- Tre eller fler lika i rad försvinner och ger poäng.
- Fyra eller fler i rad ger ett glödande bär. När det försvinner rensas hela raden och kolumnen.
- Du har 20 drag per nivå. Målet är 900 poäng på nivå 1 och höjs med 200 för varje nivå.
- Kedjereaktioner ger fler poäng.
- Om du väntar en stund visar spelet ett möjligt drag.

### Ormen
- Styr med svep, knapparna på skärmen, piltangenterna eller W A S D. P pausar.
- Varje bär gör ormen längre och lite snabbare.
- Spelet är slut när ormen kör in i kanten eller sig själv.

### Gun Shot
- Håll fingret på planen och dra i sidled. Kanonen skjuter så länge du håller. På dator: piltangenter och mellanslag, P pausar.
- Myggor tål 1 skott (10 poäng), getingar 2 (20 poäng) och skalbaggar 5 (50 poäng).
- Fånga hjortron som faller ner för trippelskott i 8 sekunder.
- Du har 3 liv och förlorar ett när ett kryp når marken. Var tolfte träff börjar en ny, snabbare våg.

## Installera som app
- **iPhone:** öppna länken, tryck på Dela och välj "Lägg till på hemskärmen".
- **Android:** öppna länken och tryck på "Installera", eller välj "Installera app" i Chromes meny.

Efter första gången fungerar spelet även utan internet.

## Filer

| Fil | Vad den gör |
| --- | --- |
| `index.html` | Hela spelet: utseende, figurer och spelkod |
| `manifest.webmanifest` | Appens namn, färger och ikoner |
| `sw.js` | Sparar spelet i mobilen så att det fungerar offline |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Appikonen i olika storlekar |

## Ändra spelet
Inställningarna finns i `index.html`, under raden "Inställningar som är lätta att ändra":

| Namn | Betydelse | Värde nu |
| --- | --- | --- |
| `COLS`, `ROWS` | Bärmatchens storlek | 7 x 8 |
| `MOVES` | Antal drag per nivå | 20 |
| `goalFor` | Poängmål per nivå | 700 + nivå x 200 |
| `SNAKE_N` | Ormens spelplan, rutor per sida | 15 |
| `SNAKE_START` | Ormens startfart, lägre är snabbare | 190 |
| `SNAKE_MIN` | Ormens högsta fart, lägre är snabbare | 85 |
| `GUN_LIVES` | Antal liv i Gun Shot | 3 |
| `GUN_RATE` | Sekunder mellan skotten | 0,21 |
| `BUGS` | Krypens tålighet (`hp`), fart (`v`), poäng (`p`) och storlek (`s`) | se koden |

`GUN_LIVES`, `GUN_RATE` och `BUGS` ligger under rubriken "GUN SHOT" längre ner i `index.html`.

## Viktiga funktioner i koden

| Funktion | Vad den gör |
| --- | --- |
| `startM` | Startar en ny omgång Bärmatch |
| `tryswap` | Byter plats på två bär, räknar poäng och fyller på nya |
| `runs` | Hittar tre eller fler lika i rad |
| `findMove` | Letar upp ett möjligt drag (används för tips) |
| `resetS`, `play`, `pause` | Nollställer, startar och pausar Ormen |
| `step` | Flyttar ormen en ruta och kollar krockar |
| `draw` | Ritar ormen och bäret |
| `beep` | Spelar ljudeffekter |
| `resetG`, `playG`, `pauseG`, `endG` | Nollställer, startar, pausar och avslutar Gun Shot |
| `stepG`, `drawG` | Flyttar och ritar kanon, skott och kryp |
| `bang` | Spelar skottljudet |
| `show` | Byter mellan spelen |

Nivå, rekord och ljudval sparas bara i spelarens egen webbläsare.
