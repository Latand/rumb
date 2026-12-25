<p align="center"><img src="docs/banner.webp" alt="Румб: a merchant ship with a compass on its sail, a harbour town and a pirate brig" width="100%"></p>

<h1 align="center">Румб</h1>

<p align="center">A sea trading game in Ukrainian for primary school children.<br>Buy cheap, sail across the Mediterranean, sell dear, and learn the flags of the world.</p>

<p align="center"><a href="https://latand.github.io/rumb/"><b>▶ Play in the browser</b></a> · <b>English</b> · <a href="README.uk.md">Українська</a></p>

## Screenshots

<p align="center">
<img src="docs/screens-en-1.webp" alt="The first trip, where a merchant explains what to do, and the map" width="400">
<img src="docs/screens-en-2.webp" alt="The trip card for Barcelona and the market in Naples" width="400">
<img src="docs/screens-en-3.webp" alt="A delivery task and a pirate fight" width="400">
<img src="docs/screens-en-4.webp" alt="A flag card for Chile and the end of the daily lesson" width="400">
</p>

## What a child learns

- **Trade and arithmetic.** Price, cost of the road, profit. Every sale shows the sum: what you get, what you paid, what is left.
- **Geography.** 15 port cities, the countries around the Mediterranean, seas and islands, all named on the map. Some tasks name only a country, or show only its flag.
- **Flags.** 195 countries: the 193 members of the UN, the Vatican and Palestine, each with its shape on the map.
- **Reading.** Short, simple Ukrainian phrases next to clear pictures.

There is no timer. Pirates never sink the ship, and if the money runs out, a fisherman helps.

## How the flag lessons work

The cards use spaced repetition: the better a flag is known, the longer the gap before it is asked again.

1. A new flag is shown first and asked about a little later.
2. After each correct answer it returns in **1, 3, 7, 14, 30 and then 60 days**.
3. After a mistake it comes up again in the same lesson and once more the next day.
4. A daily lesson has up to 15 cards, at most 5 of them new, and then it ends.
5. Anyone who wants more can take up to 10 new flags at a time, as often as they like. These join the same schedule.

Wrong options look more and more like the right flag as the child improves. Flags that cannot be told apart never appear together.

## Saves and privacy

- The game and the learned cards are saved in the browser on the same device. They do not move to another browser or device, and clearing site data erases them.
- There are no accounts, ads or analytics, and the game makes no requests to other sites.

## Run it locally

It is a static site with nothing to install or build.

```sh
git clone https://github.com/Latand/rumb.git
cd rumb
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening `index.html` directly as a file does not work properly, because the flags and country maps are loaded separately.

## Files

| Path | What is inside |
| --- | --- |
| `index.html` | The whole game: layout, styles, drawings, sea map and logic |
| `flags.json` | 195 flags |
| `maps/` | Country maps for the flag cards |
| `fonts/` | Rubik and Unbounded, reduced to the letters the game needs |
| `docs/` | Pictures for this page |
| `LICENSE` | MIT licence for the game's own code |
| `licenses/` | Licence texts of third-party material |

## Credits

| Material | Source | Terms |
| --- | --- | --- |
| Coastlines and borders | [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas) | Public domain; [ISC](licenses/world-atlas-ISC.txt) for the package |
| Flags | [country-flags](https://github.com/hampusborgos/country-flags) | Public domain |
| Some flags | [flag-icons](https://github.com/lipis/flag-icons) | [MIT](licenses/flag-icons-MIT.txt) |
| Rubik typeface | [Google Fonts](https://fonts.google.com/specimen/Rubik) | [SIL OFL 1.1](licenses/Rubik-OFL.txt) |
| Unbounded typeface | [Google Fonts](https://fonts.google.com/specimen/Unbounded) | [SIL OFL 1.1](licenses/Unbounded-OFL.txt) |

The ships, goods, cities and people were drawn for this game. What was changed in the third-party data is described in [CREDITS.md](CREDITS.md).

## Licence

The game's own code, including the drawings in it, is under the [MIT licence](LICENSE).

The map data, flags and fonts are not covered by it. They keep their own terms, listed in [Credits](#credits).
