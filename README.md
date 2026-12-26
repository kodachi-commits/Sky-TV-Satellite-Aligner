# Sky Dish Setup Finder

A free web page that shows how to align a Sky or Freesat dish (Astra 28.2°E) anywhere in the UK.

**Live page:** `https://YOUR-USERNAME.github.io/Sky-TV-Satellite-Aligner/` (replace `YOUR-USERNAME`)

## Features

- Search by postcode, town or latitude and longitude, tap the map, or use your current location
- Enter up to 20 locations at once, one per line
- Compass bearing, elevation, LNB skew and suggested dish size
- Heights of obstructions that would block the signal
- Step-by-step setup guide and printable settings
- Save and compare locations
- Information on where the satellites are

## How to use it

1. Type one or more locations in the box, one per line, then press **Find**.
2. Tap **Full setup** on a result for the diagrams and instructions.
3. Point the dish using the compass bearing, set the LNB skew, then fine-tune on your box's signal quality screen.

## Accuracy

- Figures are calculated estimates. Always fine-tune on the signal screen.
- Compass bearings include an allowance for magnetic declination, based on the World Magnetic Model for mid-2027. Declination slowly changes.
- Metal and brickwork can upset a compass.
- The dish size is a rule of thumb, not a coverage guarantee.

## Privacy

There are no accounts or analytics in the page's code. Saved locations stay in your browser. Postcode and place searches are sent to [postcodes.io](https://postcodes.io), and the map and its library load from OpenStreetMap and jsDelivr. GitHub hosts the page. These services may log requests under their own policies.

## Hosting your own copy

1. Upload `index.html` to a public GitHub repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, then **main** and **/ (root)**, and save.

The page is a single HTML file with no build step.

## Safety

Don't work at height alone, in bad weather or near overhead cables. If the dish is hard to reach, use a professional installer. Flats, rented homes and listed buildings may need permission.

## Credits

- Postcode and place lookup: [postcodes.io](https://postcodes.io)
- Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
- Map library: [Leaflet](https://leafletjs.com)

This project is not affiliated with or endorsed by Sky, Freesat or SES.
