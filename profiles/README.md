# Map another community

Start with the [demo profile](demo) for a local JSON file or a public JSON feed. The [Winnipeg profile](winnipeg/README.md) shows how to import a city website and add local skating schedules.

## Create a profile

1. Copy `profiles/demo` to a folder such as `profiles/north_lake`. Start the folder name with a lowercase letter and use only lowercase letters, digits and underscores.
2. Edit [config.json](demo/config.json). Set `title`, an IANA `timezone`, the `locality` for map searches and the `center` as `[latitude, longitude]`. Remove the demo labels or replace them with `[text, latitude, longitude]` entries.
3. Replace [rinks.json](demo/rinks.json) or set `source` in the configuration to an HTTPS feed. Use data you have permission to republish and keep its attribution.
4. From the repository root, run `python update_rinks.py --profile north_lake` and open `site/index.html`.

To publish this profile, put its folder name in [profile.txt](../profile.txt) and set the schedule time zone in the [Pages workflow](../.github/workflows/pages.yml). Run `python -m unittest -v` before publishing.

## Listing format

Supply an array of listings or an object with a `rinks` array.

```json
[
  {
    "name": "Example Pond",
    "address": "1 Example Road",
    "type": "pond",
    "status": "Open",
    "latitude": 45.42,
    "longitude": -75.69,
    "note": "Fictional example"
  }
]
```

Only `name` is required. Provide both coordinates or neither. Without a pin, the listing offers a map search. Status accepts `Open`, `Closed` or `Verify`. Unknown values become `Verify`. Omit `type` for a pleasure rink and optionally provide an `area`. The value `Pond` is reserved.

## Custom importers

For HTML or another source format, add a trusted `provider.py` like [Winnipeg’s importer](winnipeg/provider.py).

| Function | Result |
| --- | --- |
| `parse(text)` | Yields `[name, address, status, area, note]` per rink |
| `key(text)` | Normalized text for matching names and addresses |
| `geocode(address)` | A `(latitude, longitude)` pair or `None` |

Optional `locations.json` rows use `[name, address, latitude, longitude, note]`. The importer checks them before geocoding. In `config.json`, use `pairs` of nearby rink names to preserve their relative direction at low zoom.

## Offline map layers

**Standard** uses an optional `geometry.json` with five groups of paths for parks, water and three road classes. Each path lists alternating x and y coordinates in Web Mercator pixels at zoom 16, relative to the configured `origin`.

**Satellite** requires a north-up Web Mercator (EPSG:3857) image named `satellite.webp` in the profile folder. Set `satellite` in [config.json](winnipeg/config.json) with `bounds` as `[[south, west], [north, east]]` in degrees, a display `date` and attribution HTML in `credits`. The build embeds the image and enables the Satellite button.

Use trusted configuration, templates and attribution HTML. Preserve the credits for all map layers.
