# Bochum Christmas Trip – Live Map

A live web app for the trip to the Bochum Christmas market on Friday, 4 December 2026.

- 3D map (MapLibre + OpenFreeMap, no API key) with a walking character that follows your GPS
- Live location with timestamp, accuracy, speed, heading, distance walked
- Trains and buses: journey planner (line, train number, platform, delay, duration) and live departures near you, via Transitous
- Nearby places from OpenStreetMap (food, cafés, toilets, ATMs, pharmacies and more) with walking routes
- Works on iPhone, Android and laptop screens

GPS only works over **https**, so the app needs to be hosted. Opening the file directly won't work.

## Deploy on Vercel (about 2 minutes)

**Option A: CLI**
```bash
npm i -g vercel
cd bochum-live
vercel --prod
```

**Option B: GitHub**
1. Create a new GitHub repo and upload these files (index.html, manifest.webmanifest, icon-*.png).
2. On vercel.com: Add New, then Project, then import the repo. Keep the framework preset as "Other" and deploy.

GitHub Pages also works: Settings, then Pages, then Deploy from branch `main` / root.

## On the iPhone
1. Open the https link in **Safari**.
2. Tap **Start live tracking** and allow location (and motion, for the compass).
3. Tap Share, then **Add to Home Screen**, to get it as a full-screen app.

If location was denied: go to Settings, then Privacy & Security, then Location Services, then Safari Websites, and set it to "While Using".

## Data sources
- Map tiles: OpenFreeMap / © OpenStreetMap contributors
- Timetable: https://transitous.org/sources/ (community-run, best effort)
- Places: OpenStreetMap via the Overpass API
