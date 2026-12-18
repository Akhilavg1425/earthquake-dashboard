# Global Earthquake Monitor

**[Live demo](https://akhilavg1425.github.io/earthquake-dashboard/)**

A Leaflet dashboard of global earthquakes from the past 30 days (magnitude 2.5 and above), pulled live from the USGS earthquake feed each time the page loads.

## Features

- Three views: proportional markers, heatmap and clusters
- Filters for magnitude and depth, plus a toggle for major quakes (M5.0+)
- Tectonic plate boundaries overlay
- Day-by-day time animation
- Summary statistics, a daily timeline chart and a magnitude distribution chart
- Basemap switcher (dark, light, satellite, terrain)

## Data

- Earthquakes: [USGS FDSN Event Web Service](https://earthquake.usgs.gov/fdsnws/event/1/), GeoJSON
- Plate boundaries: Bird (2003), *An updated digital model of plate boundaries*, PB2002 dataset via [fraxen/tectonicplates](https://github.com/fraxen/tectonicplates) (ODC-By 1.0), stored in `data/plates.geojson`

## Tools

Leaflet 1.9, Leaflet.heat, Leaflet.markercluster, Chart.js, JavaScript, HTML/CSS.

## Run locally

Serve the folder with a static server (`python -m http.server`) so the plate file can load, then open `index.html`.

## Author

Akhila Vattaluri Gangireddigari, UW–Madison.
