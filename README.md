# Hi, I'm Aero

I'm a San Diego based developer and IT tech. I build web apps and keep networks and systems running. My main project right now is EYERUS.

## EYERUS

**Watch your town. Or the world.** Live at [eyerus.app](https://eyerus.app)

EYERUS puts over 62,000 public cameras, planes, ships, storms and emergency calls on one live map with 99 layers. Anyone can open the map and look around without an account. I designed it, built it and run it on my own, and in December 2026 I redesigned it after studying 22 similar sites.

![EYERUS home page](images/eyerus-home.png)

### What it does

- Over 62,000 public cameras on roads, parks and coasts in the US, plus road cameras in Canada, Europe and Asia, many with live video
- A real Earth view with day, night, city lights and this hour's clouds
- A live Now feed of fires, crashes, storms and quakes, with the nearest camera's picture when there is one
- Fly along behind a real airliner, or ride from one live camera to the next
- Live planes, helicopters, ships, ports, buses and trains
- Weather radar and warnings, hurricanes, wildfires, earthquakes, smoke and flooding, plus ten famous storms you can replay
- Live 911 and dispatch calls from 87 sources in 37 states and Toronto, and police and fire radio from over 300 scanner systems
- Front lines for eight wars, military aircraft, power plants, data centers, undersea cables and over 16,000 satellites
- Type your town to see what's happening there, or play a daily game guessing where a camera is

![Planes over Los Angeles on the EYERUS flights layer](images/eyerus-flights-layer.png)

### How it's built

- **Backend:** Node.js 22 with no outside npm packages, using Node's built in SQLite
- **Frontend:** plain JavaScript and MapLibre GL, with map layers that only load when you turn them on so the page stays fast
- **Data:** public feeds from NOAA and the National Weather Service, USGS, NASA, the FAA, state DOTs, OpenStreetMap, CelesTrak and more, each credited on the site
- **Hosting:** Docker on Railway with DNS through Cloudflare, deployed automatically from the main branch
- **Payments:** Stripe subscriptions for the Pro plan
- **Testing and security:** passwords stored as scrypt hashes, no ads or trackers, and every release passes 241 test suites with over 27,000 checks, plus a security suite of 2,234 attack checks

### Privacy by design

No ads, no trackers and no email address needed. EYERUS never reads a plate or a face, and without an account the map leaves out medical calls and never shows a house number.

The source code is private, but I'm happy to walk through how it works.

[LinkedIn](https://www.linkedin.com/in/aero-larson-aa9296259)
