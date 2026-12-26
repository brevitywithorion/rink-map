# rink-map

Build a public skating map and indoor skate calendar for your community. The map works offline in a single HTML file, with no API key required.

**Winnipeg** · [Open the map](https://yuorme.github.io/rink-map/) · [Browse the calendar](https://yuorme.github.io/rink-map/#calendar) · [Sources and credits](profiles/winnipeg/README.md)

| [Map screenshot](docs/screenshots/map.png) | [Calendar screenshot](docs/screenshots/calendar.png) |
| :---: | :---: |
| ![Winnipeg rink pins and status filters](https://raw.githubusercontent.com/yuorme/rink-map/refs/heads/main/docs/screenshots/map.png) | ![Indoor public skating calendar and daily schedule](https://raw.githubusercontent.com/yuorme/rink-map/refs/heads/main/docs/screenshots/calendar.png) |

**Map view**

- **Find nearby rinks.** Use **Near me** to sort by distance. Your coordinates stay in your browser.
- **Combine rink types.** Show park ponds, outdoor rinks and indoor arenas together or separately.
- **Check availability.** The **Open** filter includes indoor skates underway or starting later today. A purple outline marks rinks with a session today.
- **Get directions.** Select a pin to open the rink in Apple Maps or Google Maps.

**Calendar view**

- **Compare dates.** Each day shows the number of indoor public skates. Coloured dots identify the regions hosting them.
- **Narrow the schedule.** Combine regions such as South and Central, or choose a single arena.
- **Plan your visit.** Pick a date to see local start and end times, straight-line distances and links to venue schedules.
- **Browse today’s skates.** The banner cycles through sessions. Select one to jump to its calendar entry.

Check times, fees and local ice conditions before heading out.

## Build locally

Use Python 3.12 with time zone data. Install `tzdata` if your system lacks it.

```sh
python -m pip install -r requirements.txt
python update_rinks.py
```

Open `site/index.html` or use `site/rinks.json` for the data snapshot. The default build fetches Winnipeg listings. Run `python update_rinks.py --profile demo` for a fictional map without network access.

## Map another community

Copy [profiles/demo](profiles/demo) to a new profile folder, edit `config.json` and supply `rinks.json` or an HTTPS feed. Set the folder name in [profile.txt](profile.txt) and rebuild. The [profile guide](profiles/README.md) covers custom importers, map layers and satellite imagery.

For GitHub Pages, choose **GitHub Actions** under **Settings → Pages**. The [workflow](.github/workflows/pages.yml) publishes on pushes to `main` and runs daily at 8 am Winnipeg time.

## License

[MIT](LICENSE) for original code. [Leaflet](vendor/Leaflet-LICENSE) uses the BSD license. Preserve map credits and follow each data and imagery provider’s terms.
