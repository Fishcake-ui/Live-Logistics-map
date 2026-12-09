# Live Logistics Map

> Part of the portfolio of **Abdulazeem Shaikh** · [Portfolio & CV](https://lscmdigital.org/about/) · [LSCM Digital](https://lscmdigital.org) · [All projects](https://github.com/Fishcake-ui)

**Current live version:** [lscmdigital.org/live-logistics](https://lscmdigital.org/live-logistics/)  
**Stack:** HTML, JavaScript, Leaflet 1.9, Leaflet.draw, Leaflet.heat, compromise (NLP), OpenStreetMap Nominatim, Electron

The first prototype (August 2025) of the live logistics map that now runs on [LSCM Digital](https://lscmdigital.org). It pulls logistics, supply chain and port headlines from trade press RSS feeds, extracts the places each story mentions, geocodes them and pins the stories on a world map. You can also draw and tag routes on the map.

## Features

- **News on the map:** headlines from up to 15 trade press RSS feeds (The Loadstar, Port Technology, Maritime Executive, FreightWaves, gCaptain, Journal of Commerce and others), filtered to logistics, supply chain, port and terminal stories, refreshed every six hours.
- **Automatic geocoding:** place names are pulled from each headline with the compromise NLP library and geocoded with OpenStreetMap Nominatim, keeping the most probable match.
- **Filters:** narrow the stories by country and by time window (last day, month or year).
- **Map themes:** light, dark, satellite, and a heat map of story density.
- **Route drawing:** draw polylines and tag them (for example a lane or a carrier); tags show in a popup.
- **Desktop app:** an Electron wrapper packages the map as a Windows `.exe`.

## Run it

Open `index.html` in a browser. Click a headline in the news panel to fly to its marker.

## Build the Windows app

```bash
npm install
npm start        # run in development
npm run build    # build the Windows installer into dist/
```

If Electron cannot be installed, [Nativefier](https://github.com/nativefier/nativefier) is an alternative:

```bash
npm install -g nativefier
nativefier --name "Live Logistics Map" --platform windows index.html
```

## Repository layout

```
index.html     page layout, news panel and filter controls
script.js      map, route drawing, RSS ingestion, geocoding, filters and themes
main.js        Electron entry point
package.json   Electron and electron-builder configuration
```

## From prototype to production

The version on [lscmdigital.org](https://lscmdigital.org/live-logistics/) replaces this browser-side prototype with scheduled serverless ingestion: feeds are fetched, deduplicated and classified twice a day, with automatic marker clustering and no paid APIs.

## Credits

Map data © OpenStreetMap contributors; dark tiles © CARTO; satellite tiles © Esri. Headlines link to their original publishers.

## About the author

**Abdulazeem Shaikh**, Logistics Systems Developer and Student Researcher. BBA Logistics and Supply Chain Management, Symbiosis Skills and Professional University, Pune (2025 to 2028). Founder of [LSCM Digital](https://lscmdigital.org). Lean Six Sigma Master Black Belt.

- Portfolio and CV: [lscmdigital.org/about](https://lscmdigital.org/about/)
- LinkedIn: [abdulazeem-shaikh](https://www.linkedin.com/in/abdulazeem-shaikh)
- Email: abdulazeem.shaikh@lscmdigital.org
