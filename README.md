# SkySync Flight Tracker

**SkySync** is a real-time ADS-B flight tracker and airspace intelligence web application built for the **Congressional App Challenge**. Powered by a Raspberry Pi + RTL-SDR 1090 MHz radio receiver and a cloud-backed analytics engine, SkySync goes beyond showing where planes are to help users understand the **why** behind air traffic—combining live telemetry, NEXRAD weather radar, animated atmospheric wind streamlines, FAA aeronautical charts, 7-day flight corridors, and an integrated AI Airspace Co-Pilot.

**Live Demo:** https://flight-tracker-8qg2.onrender.com

---

## Features

- **Real-Time ADS-B Tracking:** Streams live aircraft positions, altitude, ground speed, heading, track, squawk codes, and operator/model metadata captured locally via a Raspberry Pi and RTL-SDR dongle (`dump1090-fa`).
- **Wind Crab Angle & Smart Landing Predictor:** Visualizes the difference between an aircraft's ground track and magnetic nose heading (crosswind drift) and predicts likely airport approaches for descending local traffic.
- **Weather, Wind & FAA Aeronautical Overlays:** Toggle live IEM NEXRAD precipitation radar, Open-Meteo animated wind particle streamlines, and official FAA VFR Sectional, VFR Terminal (TAC), IFR Low, and IFR High enroute charts.
- **7-Day Flight Corridor Heatmap & Time Travel:** Explore 7-day traffic density heatmaps (`Leaflet.heat`), search past callsigns/hex codes to plot full flight trajectories, and scrub/replay historical airspace states in UTC.
- **Regional Airspace Analytics Dashboard:** Aggregated 7-day KPIs including lowest recorded altitude, fastest ground speed, busiest UTC hour, average crosswind drift, top airlines, top aircraft models, and recent military/special operations flights.
- **AI Airspace Co-Pilot:** Ask natural-language questions about local airspace statistics and active aircraft maneuvers.

---

## Tech Stack

- **Edge Hardware & Feeder:** Raspberry Pi, RTL-SDR USB dongle, 1090 MHz antenna, `dump1090-fa`, Python (`requests`)
- **Backend:** Python, Flask, Gunicorn, PostgreSQL (Supabase) with automatic SQLite fallback for local development
- **Frontend:** Vanilla JavaScript, HTML5 Canvas, CSS3, [Leaflet.js](https://leafletjs.com/), `Leaflet.heat`
- **External Data & Overlays:** OpenSky Network aircraft metadata, IEM NEXRAD radar, Open-Meteo wind API, FAA ArcGIS aeronautical tiles, AviationStack routes

For a full technical breakdown, database schema, and API reference, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Running Locally

SkySync automatically uses a local SQLite database if `DATABASE_URL` is not set, so you can run and test the entire web app locally in under a minute—no Raspberry Pi or external database required.

### Prerequisites
- Python 3.9+

### 1. Clone and install dependencies
```bash
git clone https://github.com/taanu747/concorde.git
cd concorde

python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r tracker/requirements.txt
```

### 2. Start the Flask web server
```bash
python3 tracker/app.py
```
The app will be available at **`http://127.0.0.1:8081`**.

### 3. (Optional) Stream simulated aircraft locally
In a second terminal (with the virtual environment activated), run the mock feeder to push live simulated flights into your local server:
```bash
python3 tracker/mock_feeder.py --target-url http://127.0.0.1:8081 --secret changeme
```
Refresh `http://127.0.0.1:8081` to see live aircraft markers appear and move on the map.

---

## Environment Variables (Production / Cloud)

For production deployments (e.g., Render or Vercel), create a `tracker/.env` file or configure the following environment variables in your host dashboard:

| Variable | Required | Description |
|---|---|---|
| `DATABASE_URL` | Optional | PostgreSQL connection string (e.g., Supabase). Falls back to local SQLite (`tracker/aircraft_history.db`) if omitted. |
| `FEEDER_SECRET` | Recommended | Bearer token required by `POST /api/update` to authenticate incoming Raspberry Pi telemetry pushes (defaults to `changeme`). |
| `GEMINI_API_KEY` | Optional | Google Gemini API key for natural-language AI Co-Pilot explanations. |

---

## Raspberry Pi Antenna Feeder Setup

To feed real 1090 MHz ADS-B radio signals from your own Raspberry Pi + RTL-SDR receiver, see the step-by-step guide in [CONTRIBUTING_DATA.md](CONTRIBUTING_DATA.md) or run the automated installer in `pi_feeder/`:

```bash
cd pi_feeder
sudo bash setup_pi.sh
```

Then configure `pi_feeder/concorde-feeder.service` with your backend URL and `FEEDER_SECRET` to run 24/7 on boot via `systemd`.

---

## Project Structure

```text
concorde/
├── README.md                    # Project overview and quick start guide
├── ARCHITECTURE.md              # System architecture diagram, DB schema & API docs
├── CONTRIBUTING_DATA.md         # Guide for connecting a Raspberry Pi ADS-B feeder
├── LICENSE                      # MIT License
├── pi_feeder/                   # Raspberry Pi edge feeder script & systemd service
│   ├── feeder.py
│   ├── setup_pi.sh
│   ├── concorde-feeder.service
│   └── requirements.txt
└── tracker/                     # Flask backend & Leaflet frontend web app
    ├── app.py
    ├── mock_feeder.py
    ├── requirements.txt
    ├── vercel.json
    ├── static/
    │   ├── app.js
    │   └── style.css
    └── templates/
        └── index.html
```

---

## License

This project is open-source under the [MIT License](LICENSE).
