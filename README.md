# rink-map

Build an interactive skating map from a local JSON file, a public JSON feed or a custom importer. Each build produces a standalone HTML file and a JSON snapshot. There is no server to maintain.

Outdoor rink icons are green for open, red for closed and amber for unconfirmed conditions. Pond listings use a diamond. Use **Near me** to sort by straight-line distance. Filter the results by status and rink type.

Select the Apple Maps or Google Maps icon in a rink’s details or calendar listing to open its location. Both links use the rink’s original coordinates, even when overlapping pins are spaced apart on the map. Rinks without coordinates stay in the list with search links for both services.

On HTTPS or localhost, the site requests location on load. Your browser asks for permission unless it already knows your choice. Allow access to see a blue dot with an accuracy circle. The map frames the nearest five matching rinks. Recenter returns to nearby results after panning. Stop clears the location and restores alphabetical order. When browser storage is available, Stop also clears location in other tabs of the same map and stays off until you enable it again. Distances update in the browser. The app does not store your position or send it to a server. Apple Maps and Google Maps links contain only the rink destination.

All rink types start selected. Hover over a type or focus it with the keyboard to read its definition. Tap **Rink types** to see the full guide. Choose one type to narrow the list, then select additional types to combine them. Select a highlighted type to remove it. Removing the last one restores all types. **All** shows every type and **None** clears the selection. Status counts below the types reflect your selection. Changing the rink type preserves the active status filter. **Reset filters** clears both filters. Use Enter or Space on a rink or pin to open its details, Tab to reach the links, and Escape to return.

The **Open** filter includes indoor rinks from local midnight until the last public skate of the day ends, including gaps between sessions. These rinks have green pins. **Later today** means a session is still to come. **Open** on a rink means a session is underway. A purple border marks indoor rinks with a public skate on the current local date, including sessions that have ended. The border pulses on the map unless reduced motion is enabled. Select a pin to see today's times.

Indoor public skate times use the local session schedule. Closed means no public skating remains today within the known schedule. Verify means hours are unconfirmed. Use the venue link to check cancellations, fees and registration. These labels do not indicate general building hours.

The banner cycles through every listed indoor public skate for the local day every six seconds, independent of filters. It starts with an active or upcoming session and labels finished sessions as ended. If there are none today, it cycles through the next day with sessions. Only skates marked free are labelled **Free indoor skate**. For other sessions, check admission with the venue.

On the map, selecting the banner zooms to the rink and opens its pin. If necessary, the map adds the indoor type to the current selection and clears a conflicting status filter. In the calendar, selecting the banner opens the session card. Use the pause and next buttons to browse at your own pace. Reduced motion starts the rotation paused.

## Calendar view

Select **Calendar** for indoor public skate sessions. Pick a day for the local times, venue links, registration notes and directions. Each day counts sessions, so two skates at the same arena count twice. Choose one or more regions to combine their sessions and rink lists. Select a region again to remove it. Removing the last one or choosing **All regions** restores every region. Choose a rink to narrow the schedule further and use **Today** to return to the current date. The calendar and map have separate filters.

Choose **Use my location** in the daily agenda to show straight-line distances to each rink. Calendar and Map share one browser location session. Stopping it in either view clears distances in both. Sessions stay in time order.

The five calendar colours distinguish regions. The map keeps its open, closed and verify colours. A rink without published session times stays on the map and has no calendar entry. A blank day means no sessions were listed in the available schedules.

## Quick start

Use Python 3.12 with time zone data installed. On Windows, install tzdata if needed.

    python -m pip install -r requirements.txt
    python update_rinks.py --profile demo
    python -m unittest -v

Open `site/index.html`. The demo contains fictional listings. Run `python update_rinks.py` to build the active profile from `profile.txt`. The included default is [Winnipeg](profiles/winnipeg/README.md).

## Map another community

1. Copy `profiles/demo` into a new folder under `profiles`. Use a lowercase name such as `north_lake`.
2. Edit `config.json`. Set the title, IANA timezone, locality for Google searches and map center as [latitude, longitude]. Remove the fictional labels or replace them with [text, latitude, longitude] entries.
3. Supply `rinks.json` locally or set `source` in the configuration to a public HTTPS JSON URL. The feed can be an array or an object with a `rinks` array. Use a source you have permission to republish.
4. Run `python update_rinks.py --profile north_lake`. To make this the published profile, put its folder name in `profile.txt` and adjust the schedule timezone in `.github/workflows/pages.yml`.

Example listing

```json
{
  "name": "Example Pond",
  "address": "1 Example Road",
  "type": "pond",
  "status": "Open",
  "latitude": 45.42,
  "longitude": -75.69,
  "note": "Fictional example"
}
```

Only the name is required. Provide both coordinates or neither. Status accepts Open, Closed or Verify. Unknown values become Verify. Omit type for pleasure rinks and optionally provide an area. The value Pond is reserved. Keep any existing source attribution in your profile.

For HTML or custom data, add a trusted `provider.py` to your profile. Implement `parse(text)` yielding [name, address, status, area, note], `key(text)` for location matching and `geocode(address)` returning (latitude, longitude) or None. Optional `locations.json` rows are [name, address, latitude, longitude, note]. A profile can also specify pairs of nearby names to preserve their relative direction at low zoom.

## Standard map

The default Standard map works offline without an API key. The optional geometry file contains five groups of projected paths for parks, water and three road classes. Coordinates are alternating x and y in Web Mercator pixels at zoom 16 relative to the configured origin. Profile configuration, template code and attribution HTML should only come from trusted contributors.

## Satellite imagery

Profiles can include an offline satellite layer. Supply a north-up Web Mercator (EPSG:3857) image called `satellite.webp` in the profile folder. Add a `satellite` object to config.json with `bounds` as [[south, west], [north, east]] in degrees, a display `date` and attribution HTML in `credits`. The build embeds the image in the map. Only profiles with imagery show the Satellite button. Outside the image footprint the Standard map remains visible.

## GitHub Pages

Select GitHub Actions in Settings → Pages. Push to main or run **Refresh rink-map** from Actions. The workflow runs tests and builds the active profile before deploying only `site/`. Scheduled builds run at 8 am in the workflow timezone. Scheduled jobs can be delayed and GitHub may disable them after 60 days of public repository inactivity.

The timestamp records the build's source check. A failed fetch or build leaves the last successful deployment in place. A warning appears after 48 hours. Always check local ice conditions.

## License

Original code is available under the [MIT License](LICENSE). Leaflet 1.9.4 retains its [BSD license](vendor/Leaflet-LICENSE). Map tiles, datasets and third-party source material retain their own terms. Preserve the map credits and see each profile for data attribution.
