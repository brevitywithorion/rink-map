# rink-map

Build a public skating map and indoor skate calendar for your community. The map works offline in a single HTML file, with no API key required.

**Winnipeg** · [Open the map](https://yuorme.github.io/rink-map/) · [Browse the calendar](https://yuorme.github.io/rink-map/#calendar) · [Sources and credits](profiles/winnipeg/README.md)

<p align="center">
  <img src="docs/screenshots/map.png" width="49%" alt="Winnipeg map with colour-coded rink pins, type and status filters, and a list of rinks">
  <img src="docs/screenshots/calendar.png" width="49%" alt="Indoor public skating calendar with regional filters, daily session counts and a Richmond Kings listing">
</p>

Filter by rink type and status, or pick a date and region to find indoor skates. **Near me** sorts rinks by distance. Your coordinates stay in your browser.

The **Open** filter includes indoor sessions underway or starting later today. Check the listed times, fees and local ice conditions before heading out.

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
