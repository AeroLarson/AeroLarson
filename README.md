# Hi, I'm Aero

I'm a developer and IT tech in San Diego. I build web apps and keep networks and systems running.

[eyerus.app](https://eyerus.app) · [LinkedIn](https://www.linkedin.com/in/aero-larson-aa9296259)

## EYERUS

**Watch your town. Or the world.** EYERUS puts more than 85,000 public cameras on one live map, along with planes, ships, storms and emergency calls. I design, build and run it.

**[Open the live map](https://eyerus.app/map)** (no account needed)

[![The EYERUS homepage: a live globe with the planes that are up right now](images/eyerus-home.jpg)](https://eyerus.app)

| | |
|---|---|
| ![The live map, with cameras, planes and today's warnings](images/eyerus-map.jpg) | ![The flying view, with airways and weather radar](images/eyerus-flying.jpg) |
| The live map: 109 layers, from traffic cameras to undersea cables | Flying: airways, weather radar and live traffic |
| ![Saturn and its moons in the solar system view](images/eyerus-saturn.jpg) | ![Public land around San Diego, colored by who owns it](images/eyerus-land-sandiego.jpg) |
| Zoom out past the planets to the edge of the universe | Who owns the public land around San Diego |

### How it's built

| | |
|---|---|
| **Backend** | Node.js 22 with no npm packages, and Node's built-in SQLite |
| **Frontend** | Plain JavaScript, MapLibre GL and WebGL. Newer layers only load when you turn them on, so the page stays fast |
| **Data** | Public feeds from NOAA, USGS, NASA, the FAA, state DOTs, OpenStreetMap and many more, each credited on the site. Late data is labeled, and data that's too old leaves the map |
| **Testing** | 412 test files, plus a security suite of 2,283 checks |
| **Payments** | Stripe subscriptions for the Pro plan |
| **Hosting** | Docker on Railway, DNS on Cloudflare, deployed from the main branch |

**Privacy:** no ads, no trackers, and no email address needed to sign up. EYERUS never reads a plate or a face.

The source is private because it's a running business, but I'm happy to walk you through it.

## More of my work

| | |
|---|---|
| [![The Aeroacer homepage](images/aeroacer.jpg)](https://aeroacer.com) | [![The Case Index RT homepage](images/case-index-rt.jpg)](https://www.caseindexrt.com) |
| **[Aeroacer](https://aeroacer.com)**: the website of an aerospace consulting company. One small Node.js server, with nothing to install and nothing to build. | **[Case Index RT](https://www.caseindexrt.com)**: a web app for looking up San Diego County family law cases. Next.js, React and TypeScript, with Stripe, OpenAI and the Clio API. |

**Code you can read:** [Media Shelf](https://github.com/AeroLarson/MediaShelf), a Java desktop app for tracking books, movies and games.
