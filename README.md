<p align="center"><img src="docs/banner.webp" alt="Румб: a merchant ship with a compass on its sail, a harbour town and a pirate brig" width="100%"></p>

<h1 align="center">Румб</h1>

<p align="center">A sea trading game in Ukrainian for primary school children.<br>Buy cheap, sail across the Mediterranean, sell dear, and learn the flags of the world.</p>

<p align="center"><a href="https://latand.github.io/rumb/"><b>▶ Play in the browser</b></a> · <b>English</b> · <a href="README.uk.md">Українська</a></p>

## Screenshots

<table>
<tr>
<td width="25%" align="center"><img src="docs/screens/first-trip.webp" alt="The first trip: a merchant explains and a hand points at the button"><br><sub><b>First trip</b><br>A merchant shows what to do</sub></td>
<td width="25%" align="center"><img src="docs/screens/map.webp" alt="Map of the Mediterranean with city and country names, flags and a starred city"><br><sub><b>Map</b><br>Drag, zoom, tap a city</sub></td>
<td width="25%" align="center"><img src="docs/screens/trip.webp" alt="Trip card for Barcelona: days, food, cost, what sells there and what to buy"><br><sub><b>Trip card</b><br>Costs and prices up front</sub></td>
<td width="25%" align="center"><img src="docs/screens/market.webp" alt="Market in Naples with goods, prices and a bigger ship"><br><sub><b>Market</b><br>Cheap or dear at a glance</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screens/task.webp" alt="Task: take honey to Athens for a reward of 26 coins"><br><sub><b>Tasks</b><br>Deliver goods for a reward</sub></td>
<td align="center"><img src="docs/screens/pirates.webp" alt="Pirate ship caught in a net, with three kinds of shot to choose from"><br><sub><b>Pirates</b><br>Cannonballs, chains or a net</sub></td>
<td align="center"><img src="docs/screens/flag.webp" alt="Flag card: Chile highlighted on the map and four flags to choose from"><br><sub><b>Flag cards</b><br>Find the country's flag</sub></td>
<td align="center"><img src="docs/screens/done.webp" alt="End of the daily lesson with the option to take more new flags"><br><sub><b>Done for today</b><br>Stop, or take more flags</sub></td>
</tr>
</table>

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

Then open http://localhost:8000. Opening `index.html` as a file will not work, because the flags and country maps are loaded separately.

## Files

| Path | What is inside |
| --- | --- |
| `index.html` | The whole game: layout, styles, drawings, sea map and logic |
| `flags.json` | 195 flags |
| `maps/` | Country maps for the flag cards |
| `fonts/` | Rubik and Unbounded, reduced to the letters the game needs |
| `docs/` | Pictures for this page |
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
