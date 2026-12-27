# 🚶🗺️ The Walk

**A virtual walking machine that randomly explores Buenos Aires through Google Maps, moves physical servo-driven feet according to route distance, collects weather and Street View data, and writes an AI-generated travel diary.**

The Walk is an electronic-art project built around a question inspired by **Alfred Korzybski's** famous observation:

> The map is not the territory.

What happens when the entity doing the walking exists almost entirely inside the map?

Starting from a latitude/longitude coordinate, The Walk chooses a random direction, calculates a destination, requests a real pedestrian route from Google Maps, and begins to "walk."

Its two physical SG90 servo feet move once for approximately every meter of the virtual route.

Along the journey, the system can obtain maps, Street View images, addresses, and weather information. At the end of a route, generative AI writes a first-person journal entry as if the machine had physically experienced the trip.

```text
Current coordinates
       │
       ▼
Random bearing
       │
       ▼
Calculate destination
       │
       ▼
Google Maps Directions
       │
       ▼
Real walking route
       │
       ├──────────────► Maps / Street View
       │
       ├──────────────► OpenWeatherMap
       │
       ▼
Route distance
       │
       ▼
Servo feet "walk"
       │
       ▼
Destination reached
       │
       ▼
OpenAI-generated diary
       │
       ▼
CSV journey archive
```

The result is part robot, part map browser, part generative travel writer, and part electronic-art installation.

---

## ✨ Features

- 🗺️ Random virtual exploration based on geographic coordinates
- 🚶 Real pedestrian routes from Google Maps
- 🎲 Random 1–360° travel bearings
- 📍 Persistent latitude/longitude position
- 🦶 Two SG90 servo-driven feet
- 📏 Approximately one physical step cycle per route meter
- 🛰️ Google Maps / Street View imagery
- 🌦️ OpenWeatherMap weather data
- 🤖 AI-generated first-person travel diary
- 🖥️ Raspberry Pi display interface
- 🖼️ OpenCV-based graphical presentation in the complete installation
- 📝 CSV journey logging
- 🌐 Optional PHP page for publishing the current location
- 🖨️ Custom 3D-printed structure
- 🥧 Runs on a Raspberry Pi
- 📜 MIT licensed

---

# 🧠 Concept

A map normally represents movement through a territory.

The Walk reverses this relationship.

```text
Human traveler

body
 │
 ▼
territory
 │
 ▼
map records journey
```

The Walk instead operates as:

```text
Machine traveler

map
 │
 ▼
route data
 │
 ▼
simulated journey
 │
 ▼
physical servo movement
```

The machine never physically travels through Buenos Aires.

Its geographic position moves through data while the object itself remains in place.

The servo feet provide a mechanical representation of the distance traveled inside that digital geography.

---

# 🗺️ "The map is not the territory"

The conceptual starting point is associated with Polish-American engineer and general-semantics founder **Alfred Korzybski**.

In _Science and Sanity_ he argued that a representation should not be confused with the thing it represents.

For The Walk, that distinction becomes less obvious.

The machine experiences:

```text
location
distance
directions
street imagery
weather
addresses
```

entirely through representations supplied by APIs.

It then generates a narrative describing those representations as if they had constituted an actual physical journey.

```text
API data
   │
   ▼
machine experience
   │
   ▼
language
   │
   ▼
travel diary
```

Reference:

[Institute of General Semantics — The Map Is Not the Territory](https://generalsemantics.org/event-4967707)

---

# 🏗️ Architecture

```text
                    ┌──────────────────────┐
                    │     Raspberry Pi     │
                    │                      │
                    │      Python          │
                    └──────────┬───────────┘
                               │
            ┌──────────────────┼───────────────────┐
            │                  │                   │
            ▼                  ▼                   ▼
     Google Maps API    OpenWeatherMap API     OpenAI API
            │                  │                   │
            │                  │                   │
      route / map /         weather             journal
       Street View                              generation
            │                  │                   │
            └──────────────────┼───────────────────┘
                               │
                               ▼
                       Journey state
                               │
              ┌────────────────┼───────────────┐
              │                │               │
              ▼                ▼               ▼
         Servo feet         Display          CSV files
          GPIO2/3
```

---

# 🧰 Hardware

| Qty | Component | Purpose |
|---:|---|---|
| 1 | Raspberry Pi 2 | Main computer |
| 1 | USB Wi-Fi dongle | Network connectivity on Raspberry Pi 2 |
| 1 | **DFRobot 5" 800×480 Raspberry Pi DSI touchscreen** | Visual interface |
| 2 | SG90 servo motors | Physical walking motion |
| 2 | Rubber feet | Contact points |
| 1 | 5 V / 3 A power supply | System power |
| — | 3D-printed parts | Mechanical structure |

### DFRobot display

The current repository links to:

[DFRobot 5" 800×480 Raspberry Pi DSI Touchscreen](https://www.dfrobot.com/product-1784.html?tracking=hOuIhw4fDaJRTdy4abz04npbQC78dqxBkqVt7XMFYxEXj2s0ukWgm71wbut0ewUP)

The display connects through the Raspberry Pi DSI interface.

The original project UI was designed around an approximately:

```text
800 × 468 px
```

working area, while the panel itself has an official resolution of:

```text
800 × 480
```

---

# 🦶 Servo feet

The machine uses two SG90 servos:

```text
Right foot → GPIO2
Left foot  → GPIO3
```

as documented in the original build.

The movement loop is intentionally simple:

```python
while myDistance > 0:
    rightFoot.min()
    leftFoot.min()

    sleep(0.5)

    rightFoot.mid()
    leftFoot.mid()

    sleep(0.5)

    myDistance = myDistance - 1
```

Conceptually:

```text
1 route meter
     │
     ▼
one servo movement cycle
```

Therefore:

```text
592-meter route
≈
592 mechanical step cycles
```

The feet do not propel the enclosure across the floor.

They are a physical indicator of movement occurring inside the geographic model.

---

# ⚡ Servo power

Do not power two SG90 servos directly from Raspberry Pi GPIO pins.

GPIO provides the control signal only.

Use an appropriate external 5 V supply for the servos and connect:

```text
Servo V+  → external 5 V
Servo GND → supply GND
Pi GND    → common GND
GPIO      → servo signal
```

Conceptually:

```text
                5 V supply
                 │     │
                 │     └──── Servos
                 │
                 └────────── Raspberry Pi

Pi GPIO2 ───────────────► Servo 1 signal
Pi GPIO3 ───────────────► Servo 2 signal
```

---

# 🎲 Random destination

The Walk begins with a known point:

```text
latitude
longitude
```

and chooses a random bearing:

```python
myBearing = randint(1, 360)
```

A destination at a specified distance is then calculated using spherical trigonometry:

```python
def get_point_at_distance(lat1, lon1, d, bearing, R=6371):
    lat1 = math.radians(lat1)
    lon1 = math.radians(lon1)
    a = math.radians(bearing)

    lat2 = math.asin(
        math.sin(lat1) * math.cos(d / R)
        + math.cos(lat1)
        * math.sin(d / R)
        * math.cos(a)
    )

    lon2 = lon1 + math.atan2(
        math.sin(a)
        * math.sin(d / R)
        * math.cos(lat1),
        math.cos(d / R)
        - math.sin(lat1) * math.sin(lat2)
    )

    return (
        math.degrees(lat2),
        math.degrees(lon2),
    )
```

where:

```text
R = 6371 km
```

is the approximate mean radius of Earth.

---

# 🧭 Bearing

A bearing defines the direction from the current position:

```text
          0° / 360°
              N
              │
              │
270° W ───────┼─────── E 90°
              │
              │
              S
             180°
```

By randomly selecting:

```text
1° ... 360°
```

The Walk does not choose where it wants to go based on landmarks or objectives.

The direction begins as chance.

---

# 🚶 Google Maps route

The calculated point is only a geometric destination.

A real pedestrian cannot necessarily walk in a straight line between two coordinates.

The Walk therefore asks the **Google Maps Directions API** for an actual walking route.

```text
Origin
  │
  ▼
Random geometric destination
  │
  ▼
Google Directions API
  │
  ▼
Pedestrian route
  │
  ▼
Real route distance
```

This distinction is important.

A geometric destination:

```text
500 m away
```

may produce a walking route substantially longer than 500 meters because of:

- blocks
- buildings
- railway lines
- parks
- highways
- rivers
- inaccessible areas

The machine follows the map's routing logic rather than the straight line used to choose its destination.

---

# 🌎 Google Maps Platform

The complete installation uses Google Maps Platform for several functions:

- reverse geocoding
- pedestrian directions
- route maps
- Street View imagery
- destination addresses

Official documentation:

[Google Maps Platform](https://developers.google.com/maps)

Relevant APIs include:

- [Directions API](https://developers.google.com/maps/documentation/directions)
- [Geocoding API](https://developers.google.com/maps/documentation/geocoding)
- [Street View Static API](https://developers.google.com/maps/documentation/streetview)

A Google Cloud project, API key, and appropriate billing configuration are required.

---

# 📷 Street View

The complete installation retrieves Google Street View imagery during the journey.

The project documentation describes taking photographs around changes in route direction.

Conceptually:

```text
Route step
    │
    ▼
Coordinate
    │
    ▼
Street View API
    │
    ▼
Virtual photograph
```

The resulting image becomes part of the machine's memory of a place it never physically visited.

---

# 🌦️ OpenWeatherMap

Weather conditions are requested for the current geographic position using:

**[OpenWeatherMap API](https://openweathermap.org/api)**

The returned information becomes additional material for the journey diary.

For example:

```text
location
+
distance
+
weather
+
address
       │
       ▼
AI prompt
```

A diary entry can therefore describe the weather associated with the machine's virtual position.

---

# 🤖 Generative travel diary

At the end of the journey, The Walk uses the **OpenAI API** to produce a first-person travel-diary entry.

The machine receives structured facts such as:

```text
distance traveled
destination
weather
address
```

and transforms them into narrative language.

Conceptually:

```text
Structured data

Distance: 2705 m
Weather: clear sky
Destination: Buenos Aires
          │
          ▼
      OpenAI API
          │
          ▼
Narrative diary
```

A historical output from the project described the machine as feeling exhausted, relieved, satisfied, and grateful after reaching its destination.

That transformation is central to the project:

```text
machine-readable telemetry
         │
         ▼
anthropomorphic narrative
```

---

# 🧠 AI note

The Walk was originally developed in **2023**, when OpenAI SDK examples and model interfaces differed from current releases.

If the historical source no longer runs unchanged with a current OpenAI Python package, update only the API integration while preserving the project's route and diary logic.

Current documentation:

[OpenAI API documentation](https://platform.openai.com/docs/)

---

# 🖥️ Graphical installation vs. GitHub version

This distinction is important.

## Complete installation

The original exhibition/full version includes graphical presentation using:

```text
OpenCV / CV2
PIL
Google Maps images
Street View images
route graphics
journal screens
```

The screen cycles through visual material representing the journey.

---

## Current public GitHub source

The current repository provides:

```text
thewalk_text.py
```

which is a **text-mode version**.

It is functional for the main journey logic but does not include all of the image-management, graphical overlay, and presentation code used in the complete installation.

This makes the public version easier to study and reproduce while keeping the main system intact.

---

# 🖼️ Screen workflow

The full installation uses the DFRobot display to show information such as:

```text
Route map
    │
    ▼
Street View image
    │
    ▼
Walking progress
    │
    ▼
Destination
    │
    ▼
AI diary
```

OpenCV is used for screen composition.

One practical problem was that Google Maps imagery and the display use different aspect ratios.

Rather than simply stretching every image, the graphical version composes content to fit the display while retaining usable proportions.

---

# 📝 CSV data

The Walk stores its state and journey history in CSV files.

The current repository contains:

```text
coordinates.csv
thewalklog.csv
thewalkjournal.csv
```

---

## `coordinates.csv`

Stores the current virtual position.

Conceptually:

```csv
latitude,longitude
```

Only the active location is required.

After a successful movement, this becomes the origin of the next journey.

```text
Journey 1 destination
        │
        ▼
Journey 2 origin
        │
        ▼
Journey 2 destination
        │
        ▼
Journey 3 origin
```

The machine therefore gradually moves away from its initial coordinate.

---

## `thewalklog.csv`

Stores information about each route.

The project documentation describes fields including:

```text
timestamp
origin latitude
origin longitude
destination latitude
destination longitude
distance
map image
Street View snapshot
weather
```

Historical example:

```csv
2023-09-04 09:27:22.558367,
-34.561641,
-58.4819516,
-34.564203,
-58.48763710000001,
592,
'/home/roni/images/route-....jpg',
'/home/roni/images/snap-....jpg',
'clear sky'
```

The public text-mode version may not generate all graphical-file fields used by the complete installation.

---

## `thewalkjournal.csv`

Stores the generated travel-diary entries.

This separates:

```text
machine telemetry
```

from:

```text
machine narrative
```

and makes both available for later analysis or exhibition.

---

# 🌐 Publishing the current location

The repository also contains:

```text
coordinates.php
map.php
```

These support an optional web component for publishing the machine's current virtual location.

Conceptually:

```text
The Walk
   │
   ▼
current coordinates
   │
   ▼
web server
   │
   ▼
coordinates storage
   │
   ▼
embedded map
```

The web server is not required for the local walking process.

It is an optional way for remote viewers to see where the machine currently believes itself to be.

---

# 📁 Repository structure

```text
TheWalk/
├── LICENSE
├── README.md
├── coordinates.csv
├── coordinates.php
├── map.php
├── thewalk_text.py
├── thewalkjournal.csv
└── thewalklog.csv
```

### `thewalk_text.py`

Main public Python application.

Handles the text-mode walking logic and API integration.

### `coordinates.csv`

Current virtual latitude/longitude.

### `thewalklog.csv`

Journey telemetry and route history.

### `thewalkjournal.csv`

AI-generated diary entries.

### `coordinates.php`

Optional web endpoint associated with publishing current coordinates.

### `map.php`

Optional web page for displaying the location on a map.

### `LICENSE`

MIT License.

---

# 🚀 Installation

## 1. Install Raspberry Pi OS

Write a current Raspberry Pi OS image to a microSD card.

The original build used:

```text
Raspberry Pi 2
+
USB Wi-Fi dongle
```

but the software can also be adapted to newer Raspberry Pi models.

---

## 2. Configure networking

Connect the Raspberry Pi to the network.

On a Raspberry Pi 2, use the USB Wi-Fi adapter or Ethernet.

Enable SSH if remote administration is required.

---

## 3. Clone the repository

```bash
git clone https://github.com/ronibandini/TheWalk.git
cd TheWalk
```

---

## 4. Create a Python environment

On current Raspberry Pi OS releases, using a virtual environment is recommended:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
```

---

## 5. Install Python dependencies

The original installation documentation includes packages such as:

```text
OpenCV
NumPy
haversine
screeninfo
OpenAI
```

A modern starting point is:

```bash
pip install numpy
pip install opencv-python
pip install haversine
pip install screeninfo
pip install openai
```

The complete graphical build also uses PIL/Pillow:

```bash
pip install pillow
```

Depending on the Raspberry Pi OS version, OpenCV may be easier to install using the distribution package:

```bash
sudo apt install python3-opencv
```

rather than compiling historical versions from source.

---

# 🔑 API configuration

The Walk requires credentials for three external services.

```text
Google Maps Platform
OpenWeatherMap
OpenAI
```

Create keys for each service and configure them in the Python application.

Do not commit real API keys to a public repository.

A better modern approach is to use environment variables:

```bash
export GOOGLE_MAPS_API_KEY="..."
export OPENWEATHER_API_KEY="..."
export OPENAI_API_KEY="..."
```

and read them in Python using:

```python
import os

google_key = os.environ.get("GOOGLE_MAPS_API_KEY")
weather_key = os.environ.get("OPENWEATHER_API_KEY")
openai_key = os.environ.get("OPENAI_API_KEY")
```

---

# 📍 Set the initial location

Edit:

```text
coordinates.csv
```

and provide the desired initial latitude and longitude.

The original project is designed to wander through:

```text
Buenos Aires, Argentina
```

but the same algorithm can start elsewhere if the required Google services have coverage.

---

# 🦶 Connect the servos

The original wiring uses:

```text
Servo 1 → GPIO2
Servo 2 → GPIO3
```

with external servo power.

Confirm the numbering convention used by the Python GPIO library before wiring.

On Raspberry Pi systems:

```text
BCM GPIO number
```

and:

```text
physical header pin number
```

are not the same thing.

---

# ▶️ Run

The current repository script is:

```bash
python3 thewalk_text.py
```

The public version runs the core journey in text mode.

---

# 🌐 Optional map site

To publish the current location, copy:

```text
coordinates.php
map.php
```

to a PHP-capable web server and configure the Python program with the appropriate endpoint.

Protect the write endpoint if the server is publicly reachable.

---

# 🖨️ 3D-printed structure

The custom mechanical parts are available on Cults3D:

**[The Walk — a machine to walk maps](https://cults3d.com/en/3d-model/gadget/the-walk-a-machine-to-walk-maps)**

The package contains:

```text
Base.stl
BasePantalla.stl
PanMarco.stl
PanSobre.stl
TapaServo.stl
```

Published printing settings:

```text
Material: PLA
Supports: No
```

The printed parts form the servo-foot structure and screen support.

---

# 🎥 Demo

## The Walk

**[▶️ Watch on YouTube](https://www.youtube.com/watch?v=2kpLPy73JuQ)**

The demonstration shows the screen, servo-driven feet, virtual route progression, and physical form of the installation.

---

# 🔬 Ideas for extending the project

1. **🧭 Long-term autonomous expedition** — allow the machine to continue indefinitely while plotting its complete historical route and diary on a web map.

2. **🧠 Persistent travel memory** — provide previous diary entries and visited locations to the language model so its writing gradually develops a history of places already encountered.


---

# 📰 External references

## 🔧 Hackaday.io

### The Walk

The complete project page documents:

- Raspberry Pi 2
- servo feet
- random bearing calculation
- Google Maps
- Street View
- OpenWeatherMap
- OpenAI
- route-to-step conversion
- CSV logs
- graphical screens

**[The Walk — Hackaday.io](https://hackaday.io/project/192682-the-walk)**

and is included in the author's:

**[Artificial Intelligence Projects collection](https://hackaday.io/list/192684-artificial-intelligence-projects)**

---

# 🛠️ DFRobot Maker Community

## The Walk, artistic walking machine

DFRobot Maker Community published a detailed build covering:

- parts
- Raspberry Pi setup
- Python dependencies
- API configuration
- servo movement
- CSV files
- optional web map
- generated diary entries

**[Explore The Walk: AI-Driven Artistic Walking Machine — DFRobot Maker Community](https://community.dfrobot.com/makelog-313497.html)**

---

# ✍️ Medium

## La máquina de caminar mapas

The Spanish-language project article explains the conceptual origin and complete graphical installation.

It covers:

- Alfred Korzybski
- random bearings
- Google Maps routing
- Street View snapshots
- OpenWeatherMap
- ChatGPT diary generation
- CV2 screen presentation
- CSV logs
- physical construction
- public text-mode GitHub version
- web location reporting

**[La máquina de caminar mapas — Medium](https://bandini.medium.com/the-walk-la-m%C3%A1quina-de-caminar-mapas-4cd75a607f29)**

---

# 🖨️ Cults3D

## The Walk — a machine to walk maps

The downloadable enclosure/mechanical package contains five STL files for the servo feet and screen structure.

**[The Walk — Cults3D](https://cults3d.com/en/3d-model/gadget/the-walk-a-machine-to-walk-maps)**

---

# 📚 Conceptual and technical references

- **[Institute of General Semantics — The Map Is Not the Territory](https://generalsemantics.org/event-4967707)**
- **[Google Maps Platform](https://developers.google.com/maps)**
- **[Google Maps Directions API](https://developers.google.com/maps/documentation/directions)**
- **[Google Street View Static API](https://developers.google.com/maps/documentation/streetview)**
- **[OpenWeatherMap API](https://openweathermap.org/api)**
- **[OpenAI API](https://platform.openai.com/docs/)**
- **[Raspberry Pi](https://www.raspberrypi.com/)**
- **[DFRobot 5" Raspberry Pi DSI display](https://www.dfrobot.com/product-1784.html?tracking=hOuIhw4fDaJRTdy4abz04npbQC78dqxBkqVt7XMFYxEXj2s0ukWgm71wbut0ewUP)**

---

# 📕 Contracultura Maker

The Walk belongs to a broader collection of machines that explore unusual relationships between software, physical objects, artificial intelligence, maps, literature, and technological systems.

More projects and context are collected in:

**[Contracultura Maker — book](https://bandini.medium.com/libro-de-contracultura-maker-94d1bb0d951c)**

---

# 🔗 You may also be interested in...

Other projects by **Roni Bandini** combining artificial intelligence, physical machines, data, and generative narratives.

## 🦷📰 Yrigoyen

**A wind-up chattering-teeth automaton that reads current news and rewrites it with an optimistic tone using a UNIHIKER and generative AI.**

Like The Walk, it converts external data into machine-generated narrative and presents it through a physical object.

**[github.com/ronibandini/yrigoyen](https://github.com/ronibandini/yrigoyen)**

---

## 📺🧠 Tachistoscope

**A Raspberry Pi media-art machine combining video manipulation, physical controls, historical imagery, and generative text.**

Another project where software data and generated language become part of an intentionally physical installation.

**[github.com/ronibandini/Tachistoscope](https://github.com/ronibandini/Tachistoscope)**

---

## 🤖⚙️ Elektro

**A full-scale ESP8266-controlled reconstruction of the 1939 Westinghouse Elektro robot using motors, audio, smoke, and recycled materials.**

Another machine where visible physical movement is as important as the software controlling it.

**[github.com/ronibandini/elektro](https://github.com/ronibandini/elektro)**

---

# ⚠️ Notes

## The machine does not physically traverse the route

The servos represent virtual movement.

The geographic position changes in software:

```text
coordinates
+
routing
+
API data
```

while the installation remains physically stationary.

---

## Public source vs. exhibition version

The current GitHub repository exposes the functional:

```text
thewalk_text.py
```

text-mode implementation.

The complete installation described in the project documentation contains additional graphical code for:

- route imagery
- Street View photographs
- overlays
- full-screen presentation

Do not assume those graphical components are present in the public script.

---

## API costs and quotas

Google Maps Platform, OpenWeatherMap, and OpenAI have their own:

- pricing
- quotas
- rate limits
- authentication rules

These can change over time.

Check current service documentation before running the machine continuously.

A long autonomous walk can generate many API requests.

---

## API keys

Do not publish:

```text
Google API keys
OpenWeather API keys
OpenAI API keys
```

inside a public Git repository.

Use environment variables or a local configuration file excluded through `.gitignore`.

---

## Google imagery and attribution

Google Maps and Street View content is subject to Google Maps Platform terms, including attribution and display requirements.

If the installation is exhibited publicly or its generated imagery is republished, follow the current Google Maps Platform policies.

---

## Route availability

A randomly calculated destination does not guarantee that Google Maps can produce a usable pedestrian route.

A production version should handle:

```text
ZERO_RESULTS
API errors
invalid routes
water
restricted areas
missing Street View imagery
network failures
```

and select another destination when necessary.

---

## Servo wear

A kilometer-scale virtual route can cause thousands of servo movements.

For long-running installations, expect mechanical wear and consider:

- reduced motion frequency
- larger distance-per-step ratios
- higher-quality servos
- scheduled rest periods
- replaceable servo mounts

---

## Text-only companion (The Walk2)

A separate, hardware-free text version of The Walk is available:

- Demo: https://thewalk2.pythonanywhere.com/
- Code: https://github.com/MartinDeLaRocha/TheWalk2 (commit `05ee765`)

The text-only version chains walking legs through the day with scheduled rest pauses, shows complete fitted map snapshots on the home page, and records rest-stop journal entries with free street-map imagery (Esri World Street Map plus OpenStreetMap data, no API key) and map-derived descriptions. It does not use Google Street View camera imagery; when camera imagery is unavailable, the journal states that the description is map-derived rather than a fabricated camera observation.

The hardware project documented here remains the original servo-driven installation.

---

# 📜 License

The Walk is released under the **MIT License**.

See [`LICENSE`](LICENSE) for details.

---

# 👤 Author

**Roni Bandini**

Maker, AI developer, electronic artist and writer.

- 🐙 GitHub: [@ronibandini](https://github.com/ronibandini)
- 💼 LinkedIn: [Roni Bandini](https://www.linkedin.com/in/ronibandini/)
- 📸 Instagram: [@ronibandini](https://www.instagram.com/ronibandini/)
- 🐦 X: [@RoniBandini](https://x.com/RoniBandini)
- ✍️ Medium: [bandini.medium.com](https://bandini.medium.com/)
- 🛠️ Hackster: [Roni Bandini](https://www.hackster.io/roni-bandini)
- 🔧 Hackaday.io: [Roni Bandini](https://hackaday.io/ronibandini)

Buenos Aires, Argentina.
