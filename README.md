# trip-map

Tell Claude where you are going and get an interactive 3D map of the trip: the real road, where to stop and why, a day-by-day plan, and where to find fuel, food and a place to sleep.

**[See a live example: Delhi to Leh by motorcycle](https://ashmitmittal.github.io/trip-map-skill/delhi-leh/)**. It works on a phone.

![Overview: route, stops and altitude strip](docs/overview.png)

**Want one for your own trip?** Open [Claude Code](https://claude.com/claude-code), paste this line and change the two places:

```
Install the skill from https://github.com/ashmitmittal/trip-map-skill and make me a trip map from Delhi to Leh by bike
```

Claude installs the skill, plans the route and opens the map. You get one file you can open on any device and send to friends. A short drive takes about 15 minutes, a long trip longer.

The stops and tips are suggestions written by AI, so confirm fuel, road status and permits before you travel.

---

## Technical details

Everything below is for people who want to install the skill by hand, see how it works or change it.

### What the page has

- Satellite map with 3D terrain and the real road route
- Hand-picked stops with photos, a reason to stop and one practical tip each
- Day-by-day plan with realistic driving or riding times
- Altitude profile linked to the map
- Fuel, Food and Stay buttons that list real petrol pumps, eateries and stays along the road, and the longest gap between pumps
- Play Trip: a fly-through of the route at 1×, 2× or 4×
- Everything in a single HTML file, no account and no API key

![A stop close up, with its photo card](docs/stop.png)

### Install

You need [Claude Code](https://claude.com/claude-code), Python 3.9 or newer, and an internet connection. Google Chrome is optional; with it the skill can look at photo contact sheets and screenshot the finished page.

One line, if you have Node.js:

```bash
npx skills add ashmitmittal/trip-map-skill -g -a claude-code -y
```

This copies the skill to `~/.claude/skills/trip-map`. Restart Claude Code so it picks the skill up.

Or by hand, without Node.js:

```bash
git clone https://github.com/ashmitmittal/trip-map-skill.git
mkdir -p ~/.claude/skills
cp -r trip-map-skill/trip-map ~/.claude/skills/
```

### Use

Start Claude Code and ask for a trip in plain words:

```
Make me a trip map from Delhi to Leh by bike.
```

```
I'm driving from Noida to Gurugram this Saturday. Map it with a few good places to stop.
```

Claude researches the route, picks the stops, builds the page and opens it. A short city drive takes around 15 minutes; a long multi-day trip takes longer, mostly waiting on free public map and photo services.

### How it works

The work is split in two:

- **The engine** (`trip-map/scripts/tripmap.py` and `trip-map/assets/template.html`) does the mechanical part: finds the road, measures distance and altitude, collects pumps, stays and eateries from OpenStreetMap, fetches photo candidates and builds the page. It is plain Python with no packages to install.
- **Claude** supplies the judgement in one file, `trip.json`: which stops are worth making, how to split the days, what to warn about, which photos are good, and the short text on each card.

`trip-map/references/trip-format.md` documents every field of `trip.json`, and `trip-map/examples/delhi-leh.json` is a full 23-stop example.

### Status

Built and tested on macOS with Claude Code, on two routes: Delhi to Leh (963 km over mountain passes) and Noida to Gurugram (48 km city drive). It has not been tested on Windows, on Linux or in the Claude apps.

### Check before you travel

The stops, tips and warnings are written by an AI model from web research, and the pumps, stays and eateries come from OpenStreetMap, which can be incomplete or out of date. Treat the page as a plan to verify, especially for fuel range, road closures, permits and altitude.

### Data and credits

The skill and the pages it builds rely on free public services. Their terms and fair-use limits apply to you when you use it:

- Map rendering: [MapLibre GL JS](https://maplibre.org/)
- Satellite imagery: Esri World Imagery (Esri, Maxar, Earthstar Geographics). The page loads these tiles without a key. Esri's terms apply; for commercial or heavy use, get your own ArcGIS key or point the template at another imagery source.
- Terrain: Mapzen Terrain Tiles on AWS Open Data
- Roads, place names, pumps, stays and eateries: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, through OpenFreeMap, the OSRM demo server, Nominatim and Overpass
- Photos and background notes: Wikimedia Commons and Wikipedia. Each photo keeps its own licence and credit on the page.

The engine sends requests slowly and caches every answer so it stays within these services' limits. Please keep it that way if you change it.

### Licence

MIT. See [LICENSE](LICENSE).
