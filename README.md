[github_readme_for_italy_rainfall_explorer.md](https://github.com/user-attachments/files/36716012/github_readme_for_italy_rainfall_explorer.md)
# Italy 10-Year Hourly Precipitation Explorer 🌧️🇮🇹

An interactive, bilingual (**English / Italian**) web dashboard built to explore, visualize, and export **10 years of hourly historical precipitation data (2016–2026)** for **any coordinate across Italy**.

Originally developed to support motorway traffic and weather-impact analysis on Italian motorways **A9** and **A12**, this lightweight standalone tool removes the need for complex backend setups, databases, or API keys.

---

## 🌐 Live Demo

Try the dashboard directly in your browser (desktop, Android, and iOS):

**[https://ashkanfaryabi.github.io/italy-rainfall-explorer/](https://ashkanfaryabi.github.io/italy-rainfall-explorer/)**

---

## ✨ Key Features

- **Interactive Map & Coordinate Selection**
  - Click or tap anywhere on the map of Italy to select exact Latitude/Longitude coordinates.
  - Built on **Leaflet.js** with **Esri World Street Map** and **OpenStreetMap** layer support.
- **City Search & Quick Presets**
  - Search any Italian municipality via the Open-Meteo Geocoding API.
  - One-click presets for major cities (`Milano`, `Roma`, `Genova`, `Torino`, `Napoli`, `Firenze`, `Venezia`, `Palermo`).
- **Live 10-Year Hourly Archive**
  - Fetches **87,000+ hourly precipitation records** directly from the **Open-Meteo Historical Weather Archive API** (`Europe/Rome` timezone).
  - Customizable start and end dates.
- **Instant Visual Analytics (Chart.js)**
  - **KPI Summary Cards:** Total precipitation, average annual rainfall, wet hours ($> 0.1\text{ mm}$), heavy rain hours ($\ge 5\text{ mm}$), and maximum hourly intensity.
  - **Diurnal Profile:** Average hourly precipitation by hour of day ($0\text{–}23\text{h}$).
  - **Monthly Average:** Mean cumulative precipitation per month across the selected period.
  - **Annual Totals:** Yearly precipitation trends.
  - **Heavy Rain Distribution:** Frequency of heavy rain hours ($\ge 5\text{ mm/h}$) by hour of day.
- **Extreme Events Table**
  - Automatically lists the **Top 20 heaviest rainy hours** recorded at the selected location.
- **One-Click CSV Export**
  - Download the complete hourly time-series dataset (`timestamp, precipitation_mm`) directly for use in Python (`pandas`), R, Excel, or GIS tools.
- **Bilingual & Mobile-Ready**
  - Toggle seamlessly between **EN** and **IT**.
  - Responsive layout optimized for desktop, Android, and iOS browsers.

---

## 🚀 How to Use

1. Open the [Live Demo](https://ashkanfaryabi.github.io/italy-rainfall-explorer/) (or open `index.html` locally in any modern browser).
2. Click anywhere on the map, select a preset city, or search a city name.
3. *(Optional)* Adjust the **Start Date** and **End Date**.
4. Click **Load 10-Year Data** to generate KPIs, charts, and the extreme-events table.
5. Click **Download CSV** to export the full hourly dataset.

---

## 🛠️ Tech Stack & Data Sources

- **Data Source:** [Open-Meteo Historical Weather Archive API](https://open-meteo.com/) & Geocoding API
- **Mapping:** [Leaflet.js](https://leafletjs.com/) + Esri World Street Map / OpenStreetMap
- **Charts:** [Chart.js](https://www.chartjs.org/)
- **Hosting:** GitHub Pages (single-file static HTML/CSS/JS)

---

## 👤 Author

**Ashkan Faryabi**  
Transportation & Mobility Engineering — Italy

If you find this tool useful for your research, mobility analysis, hydrology, or climate projects, feel free to ⭐ star this repository or share it with your network!
