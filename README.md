# Fuel log

**Open the app:** https://nosirum.github.io/Fuel-Log/

A simple fuel and car-cost tracker that runs in your phone's browser. There are no accounts or ads, and your data stays on your phone.

- Log refuels: date, odometer, litres, price per litre and total. Fill in any two of the last three and it works out the third.
- Save the fuel station's name and GPS position. Stations you've used before are suggested by name and by distance.
- Log other costs: service, MOT, tyres, insurance, road tax, parking and more.
- Track several cars. Prices are in rand (R), distances in km and fuel economy in litres per 100 km. Fuelio backups in miles are converted to km.
- See stats: spending per month, fuel economy trend, cost per mile and your most-used stations.
- Import a Fuelio CSV backup, or a CSV exported from this app.
- Export everything as CSV.
- Add it to your home screen, and it works offline.

## Publish on GitHub Pages

1. In the repository, open **Settings › Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*. Pick the `main` branch and the `/ (root)` folder, then save.
3. After a minute, the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Put it on your phone

- **iPhone (Safari):** open the site, tap **Share › Add to Home Screen**.
- **Android (Chrome):** open the site, tap **⋮ › Add to Home screen** (or **Install app**).

The first time you tap **GPS**, allow location access.

## Your data

Entries are saved in the browser on each phone. They don't sync between phones. To keep a backup, or to move your log to another phone, use **Cars › Download CSV**, then **Import** on the other phone. Entries that are already there are skipped.

If you clear the browser's data for the site, the log is deleted. On iPhone, keep the app on your home screen; Safari can clear data for sites you haven't visited in a while.

## Moving from Fuelio

In Fuelio, go to **Settings › Backup › Export to CSV** (one file per car). Copy the files to your phone, then in Fuel log open **Cars › Import** and pick each file.
