# AI Flare Stack Monitoring

**Vision AI for industrial flare stacks and furnace flames.** The system watches a flare through a camera (or a recorded video), detects the flame and any smoke in every frame, measures how the flame looks and behaves, raises alarms when something goes wrong, and keeps a full searchable history with reports and analytics.

📄 **Full project walkthrough (PDF):** [Flare-Detection-Vision-AI.pdf](docs/Flare-Detection-Vision-AI.pdf)

> This repository is a **project showcase**: functionality, screenshots and the product brochure. The source code is not published here. See [Contact](#contact) if you would like access to the code.

---

## What it does

- **Watches the flare in real time** from a USB or network (RTSP/HTTP) camera, or from an uploaded video clip.
- **Detects flame and smoke** in every frame using AI vision models, and draws detection boxes on the live video.
- **Measures the flame:** height, area, colour, brightness/intensity, flicker and smoke density.
- **Scores flare health and risk** and estimates combustion quality, efficiency and air/fuel balance.
- **Raises alarms** (flame-out, smoke, abnormal flame and more) with severity levels and active/resolved status.
- **Adds weather context:** temperature, humidity, wind, pressure, visibility, cloud cover and air quality for the site.
- **Stores every session** so it can be searched, reviewed and reported on later.
- **Exports reports** as PDF, Excel, CSV or JSON.

## Main screens

### Dashboard: two ways to start
Start a **Live Camera** feed, or **Upload a Video** (MP4, AVI, MOV, MKV). Uploaded clips loop until stopped, and use the previous day's weather so conditions match when the clip was filmed.

![Dashboard](screenshots/01-dashboard.png)

### Cameras
Finds connected USB cameras automatically and lets you register network cameras by name and URL. Each session can be tagged with **Plant**, **Furnace** and **Location**, which later become analytics filters.

![Cameras](screenshots/02-cameras.png)

### Live Monitoring
The live video with detection overlays, next to a panel of live readings: flame size, colour, intensity, smoke, health score, risk level, weather and alarms. Operators can mark a detection as a **false positive** or **false negative** to give feedback on model accuracy.

![Live monitoring](screenshots/03-live-monitoring.png)

![Live video overlay](screenshots/03-live-video-overlay.png)

![Live stats panel](screenshots/03-live-stats-panel.png)

### Reports: one session, one report
Summary (status, health score, risk, confidence), weather, combustion analysis, flame analysis and a full alarm list, exportable to PDF, Excel or CSV.

![Reports](screenshots/04-reports.png)

![Reports with alarms](screenshots/04-reports-alarms.png)

### History
Every stored session in one table: video, date, duration, health score, risk, AI confidence and status. Search by name, open the report, or delete old sessions.

![History](screenshots/05-history.png)

### Analytics: all sessions in one view
Filter by date, video, camera, plant, furnace, risk level, alarm type or flame colour. Ten summary tiles, trend charts, an event timeline and a frame-by-frame table. The whole dashboard or any single chart can be exported.

![Analytics overview](screenshots/06-analytics-overview.png)

![Analytics filtered](screenshots/06-analytics-filtered.png)

| Flame height | Flame area |
|---|---|
| ![Flame height](screenshots/06-analytics-chart-flame-height.png) | ![Flame area](screenshots/06-analytics-chart-flame-area.png) |
| **Brightness** | **Confidence** |
| ![Brightness](screenshots/06-analytics-chart-brightness.png) | ![Confidence](screenshots/06-analytics-chart-confidence.png) |
| **Smoke density** | **Health score** |
| ![Smoke density](screenshots/06-analytics-chart-smoke-density.png) | ![Health score](screenshots/06-analytics-chart-health-score.png) |
| **Flame colour** | **Alarm distribution** |
| ![Flame colour](screenshots/06-analytics-chart-flame-color.png) | ![Alarm distribution](screenshots/06-analytics-chart-alarm-distribution.png) |
| **Weather impact** | **Performance** |
| ![Weather impact](screenshots/06-analytics-chart-weather-impact.png) | ![Performance](screenshots/06-analytics-chart-performance.png) |

**Event timeline and frame table:** click any alarm to jump to the exact frame behind it.

![Event timeline](screenshots/06-analytics-event-timeline.png)

![Frame table](screenshots/06-analytics-frame-table.png)

### Frame Detail
The saved frame with its detection box, flame and smoke values, weather, health score, a recommendation, and each AI model's processing time.

![Frame detail](screenshots/07-frame-detail-full.png)

### AI Model
Choose one or several detection models to run together; their results are combined into one decision. Runs on CPU or GPU. If a model fails to start, monitoring carries on with the built-in vision detector.

![AI model](screenshots/09-ai-model.png)

### Database, Logs, Settings
- **Database:** connection status, size, live write throughput and record counts.
- **Logs:** live view of the system log.
- **Settings:** dark/light theme, camera, resolution (up to 1920×1080), frame rate, output folder, site coordinates for weather, noise reduction and a region of interest to focus analysis on part of the frame.

![Database](screenshots/08-database.png)

![Logs](screenshots/10-logs.png)

![Settings](screenshots/11-settings.png)

### Light theme

| Dashboard | Analytics |
|---|---|
| ![Light dashboard](screenshots/13-light-dashboard.png) | ![Light analytics](screenshots/13-light-analytics.png) |

---

## Project brochure

The complete product walkthrough, with every screen and feature explained, is in the PDF:
**[docs/Flare-Detection-Vision-AI.pdf](docs/Flare-Detection-Vision-AI.pdf)**

## Contact

The source code is not included in this repository.
**If you want the code, contact me at [satyajits101@gmail.com](mailto:satyajits101@gmail.com).**
