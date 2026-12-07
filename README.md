# Lantern
**A free, open source chart and harbour app for sailors in Denmark.**

*En gratis open source-app til sejlere i Danmark: søkort, dybder og havne på ét sted, også offline.*

> ⚠️ **Not for navigation.** Tern helps you plan trips and find harbours. It does not replace official, updated nautical charts. Always check official charts and Notices to Mariners (Efterretninger for Søfarende) before you sail.

---

## Why

Good boating apps for Danish waters cost money every year. Most of that price pays for the chart data licence, not for the software. Tern aims to give Danish sailors a useful app for free, built only on open data. It will also push for Danish chart data to become open, as it already is in Finland and Norway.

## Status

🚧 **Early planning.** No usable release yet. This README describes the plan.

## Planned features

### Map
- Depth shading and depth contours for Danish waters
- Buoys, lights, beacons and other sea marks
- Harbours, marinas and anchorages on the map
- Land map with aerial photos for harbour approaches
- **Works offline:** download a region before you leave

### Harbours
- Harbour details: max draft, shore power, water, fuel, contact info, website
- Your own notes and favourite harbours, stored on your device
- Later: shared harbour notes and photos from the community

### Planning and on the water
- Plan routes and measure distances
- Show your own position, course and speed (GPS)
- Record tracks and export them as GPX
- Navigation warnings and firing warnings (skydevarsler) on the map
- Later: weather and wind from DMI

### Privacy
- No account required
- No tracking and no analytics
- Your routes, tracks and notes stay on your device unless you choose to export them

## Data sources

Denmark is the starting point. The app only uses data we're allowed to redistribute.

| Layer | Source | License / terms | Notes |
|---|---|---|---|
| Depth model (50 m) | Geodatastyrelsen – *Danmarks Dybdemodel* | Free, with source attribution | Turned into depth contours and shading. Too coarse to show single rocks and narrow channels. |
| Sea marks, harbours, marinas | OpenStreetMap / OpenSeaMap | ODbL | Crowdsourced and quality varies. You can improve it by editing OSM. |
| Land map, aerial photos | Dataforsyningen (Klimadatastyrelsen) | Free Danish public data | Base map and aerial photos for harbour approaches |
| Navigation and firing warnings, AIS | Søfartsstyrelsen (Danish Maritime Authority) | Danish public data terms | Live layers |
| Weather (planned) | DMI | Open data | Wind and waves forecast |

### Official Danish charts (ENC)

The official Danish electronic charts (S-57 ENC) are made by Geodatastyrelsen, which holds the copyright and does not publish them as open data. According to the 2026 price list, all Danish ENC cells cost **150,125 kr. a year (incl. VAT)**, and that licence only covers internal use on shore. The list doesn't include a price for using the charts in an app.

We have asked Geodatastyrelsen:
1. What a licence to show Danish ENC data in an open source app would cost, and on what terms
2. Why Danish chart data isn't released as open data, labelled "not for navigation", like in neighbouring countries:
   - **Finland:** Traficom publishes chart data as open vector data under CC BY 4.0
   - **Norway:** Kartverket publishes chart depth data (contours, depth areas, shoals) under CC BY 4.0

If the data becomes available, Tern will add it as a map layer.

## Roadmap

### Phase 0 – Data pipeline
- [ ] Download the Danish depth model and generate depth contours (e.g. 2, 3, 4, 6, 10, 20 m)
- [ ] Extract sea marks and harbours from OpenStreetMap
- [ ] Package all layers as offline vector tiles (PMTiles)
- [ ] Rebuild the data automatically on a schedule (CI)

### Phase 1 – First usable app (Denmark)
- [ ] Map with depth, sea marks and harbours
- [ ] Offline regions
- [ ] GPS position, course and speed
- [ ] Harbour details screen
- [ ] Local favourites and notes

### Phase 2 – Planning
- [ ] Routes and distance measuring
- [ ] Track recording and GPX export
- [ ] Navigation and firing warnings

### Phase 3 – More
- [ ] Weather from DMI
- [ ] Community harbour notes and photos
- [ ] Norway and Finland, using their open chart data
- [ ] Official Danish charts, if a licence or open data becomes available

## Architecture (planned)

```
            Data pipeline (runs in CI)
┌───────────────────────────────────────────────┐
│ Depth model GeoTIFF ─► GDAL contours ─┐        │
│ OSM extract ──► seamarks/harbours ────┼─► tippecanoe ─► PMTiles
│ Dataforsyningen base map ─────────────┘        │
└───────────────────────────────────────────────┘
                         │
                         ▼
               App (Android first, iOS later)
     ┌────────────────────────────────────────┐
     │ Flutter + MapLibre                     │
     │ Offline PMTiles · local SQLite         │
     │ GPS · tracks · routes · harbour notes  │
     └────────────────────────────────────────┘
```

- **App:** Flutter with MapLibre (vector maps, custom chart-style styling)
- **Map data:** vector tiles in PMTiles files, one per region, so the map works fully offline
- **Local storage:** SQLite for notes, favourites, routes and tracks
- **Pipeline:** GDAL, osmium and tippecanoe, run in CI so the data stays current

## Contributing

Ideas, issues and pull requests are welcome. Some useful ways to help right now:

- **Map your harbour in OpenStreetMap.** Better OSM harbour data (draft, shore power, water) improves Tern and every other open map. See the [OpenSeaMap harbour tagging guide](https://wiki.openstreetmap.org/wiki/OpenSeaMap/Harbours).
- **Chart styling:** help make the map look and read like a proper chart.
- **Test on the water** once there's a release.

## Attribution

Tern will show these attributions in the app:

- Contains data from *Danmarks Dybdemodel, 50 m opløsning*, Geodatastyrelsen (with download date)
- © OpenStreetMap contributors, ODbL. Sea marks via OpenSeaMap
- Contains data from Dataforsyningen / Klimadatastyrelsen
- Contains data from the Danish Maritime Authority, used in accordance with the conditions for the use of Danish public data

## License

- **Code:** GPL-3.0 (proposed)
- **Map data:** stays under each source's own license (see [Data sources](#data-sources)). Data built from OpenStreetMap is shared under ODbL.

## Disclaimer

Tern is a planning aid made by volunteers. The depth data is a 50 m grid built from averaged measurements. It can miss rocks, shoals and narrow channels, and it does not meet the requirements for official nautical charts. Never rely on Tern alone for navigation. The skipper is always responsible for using official, updated charts.
