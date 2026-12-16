# Hi, I'm Aero

I'm a San Diego based developer and IT tech. I build web apps and keep networks and systems running. My main project right now is EYERUS.

## EYERUS

**A live world map built entirely from public data.** Live at [eyerus.app](https://eyerus.app)

EYERUS pulls dozens of public data feeds onto one live map: traffic and wildfire cameras, planes, ships, storms, earthquakes, fires, police scanners and 911 dispatch calls. You save a place like Home, and it warns you when something is headed your way. I designed it, built it and run it on my own.

![Alerts EYERUS sends for a saved place](images/eyerus-alerts.png)

### What it does

- Over 60,000 public cameras across the US, Canada, Europe and Asia, about 12,000 of them with live video
- Live aircraft and ship tracking, plus the ISS and more than 16,000 satellites
- Weather radar and warnings, wildfires, earthquakes, smoke and air quality
- Police, fire and EMS radio from over 300 US scanner systems, and live 911 and dispatch calls from 37 states
- License plate reader and speed camera locations across the US
- Alerts for saved places and drives, with quiet hours and a morning briefing
- Plain text search like "fires in Australia" across nearly 100 map layers

![San Diego camera page on EYERUS](images/eyerus-cameras-san-diego.png)

### How it's built

- **Backend:** Node.js 22 with no outside npm packages, using Node's built in SQLite
- **Frontend:** plain JavaScript, with map layers that only load when you turn them on so the page stays fast
- **Data:** public feeds from NOAA and the National Weather Service, USGS, NASA, the FAA, state DOTs in 35+ states, OpenStreetMap, CelesTrak and more, each credited on the site
- **Hosting:** Docker on Railway with DNS through Cloudflare, deployed automatically from the main branch
- **Payments:** Stripe subscriptions for the Pro plan
- **Security:** passwords stored as scrypt hashes, no ads or trackers, and a local security test suite that runs before every release

### Privacy by design

EYERUS never reads plates or faces, never follows anyone, and only stores the places a user chooses to save.

The source code is private, but I'm happy to walk through how it works.

[LinkedIn](https://www.linkedin.com/in/aero-larson-aa9296259)
