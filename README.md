# Fastest Route

A phone-friendly web app that reads your GPS, finds the route with the shortest travel time, and re-checks it every 5 minutes (every minute in heavy traffic when a TomTom key is added).

Free stack: OpenStreetMap tiles, Nominatim search, OSRM routing. Live traffic is optional through a free TomTom API key, which is stored only in your browser.

## Deploy on GitHub Pages
1. Create a new public repository.
2. Upload all files in this folder to the repository root.
3. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Use on iPhone
Open the link in Safari and allow location access. Tap Share, then Add to Home Screen.
