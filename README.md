# Clock Dashboard

A clean, single-file, touch-friendly smart display dashboard designed for Echo Show browsers, bedside tablets, and always-on desk monitors. Built with vanilla HTML/JavaScript, Tailwind CSS, and Tone.js—requiring no build steps, servers, or API keys.

---

## Features

### 🕒 Clock & Dynamic Environment
- **Zero-Jitter Digital Clock & Stacked Date:** Crisp, viewport-scaled typography with `tabular-nums` so numbers never shift horizontally as minutes tick.
- **Weather-Adaptive Wallpapers:** Automatically cross-fades between high-resolution background photography matched to current local weather conditions (`Clear`, `Cloudy`, `Rain`, `Snow`) and day/night cycles.
- **Burn-In Protection:** Subtle periodic pixel-shifting to protect OLED and always-on LCD panels.
- **Offline Caching:** Caches weather and calendar data in `localStorage` for instant startup and uninterrupted display during brief network drops.

### 🌤️ Live Weather & Alerts (Open-Meteo)
- **Unified Weather Pill:** Displays current conditions icon, temperature, and description.
- **Environmental Metrics:** Customizable pills for **Feels Like**, **Precipitation Chance**, **UV Index**, **US Air Quality Index (AQI)**, **Next Sunrise/Sunset**, **Wind Speed**, and **Humidity** (plus standalone **Weather Pill** widgets).
- **Automatic Severe Weather & Frost Alerts:** Surfaces a warning pill only when actionable conditions are detected (Freeze Warning, Frost Advisory, High Wind Gusts, Thunderstorms, Freezing Rain, or Unhealthy AQI).

### 🕯️ Jewish Calendar & Shabbat Times (Hebcal)
- **36-Hour Rolling Window:** Automatically filters and displays upcoming Shabbat, Yom Tov, Parashat, Rosh Chodesh, and Omer events occurring within the next 36 hours (hiding automatically when none are imminent).
- **Live Candle-Lighting Countdown:** Highlights the Candle Lighting card in warm amber within 3 hours of Shabbat/Yom Tov and ticks down live (`in 1h 42m` → `in 12m 30s`).

### 🎧 Built-In Ambient Soundscapes (Tone.js)
Synthesizes six procedural sleep and focus soundscapes directly in the browser with zero external audio files:
1. **💨 White** — Soft low-pass filtered white noise.
2. **🌀 Fan** — Warm oscillating box-fan rumble.
3. **🌊 Brown** — Deep, soothing brown noise.
4. **🌧️ Rain** — Multi-layered rainfall mist, shower body, and randomized reverberant water droplets.
5. **🔔 Bowl** — Harmonic crystal singing-bowl sound bath rotating across nine soothing frequencies.
6. **🔱 Forks** — Multi-pitch harmonic tuning forks with crisp attack and long pure-sine resonance.

### 🌙 Display & Bedside Modes
- **Three-Stage Brightness Cycle (`☀️ Day` → `🌙 Night` → `🔴 Bedside`):** Automatically dims in the evening and shifts to a deep red/amber night-vision-preserving bedside mode during late-night hours (or cycle manually anytime).
- **⬛ Blackout Screen:** One-tap full-screen black sleep mode; tap anywhere to wake.

### 📅 Custom iCal (`.ics` / `.ical`) Calendars
- **Local File & URL Support:** Drop `.ics` or `.ical` files directly into `settings.html` (stored offline in your browser's `localStorage`) or add public `.ics` feed URLs.
- **Rolling Window & Filtering:** Automatically parses `VEVENT` entries (timed and all-day) within your configured hour window and displays them in a dedicated `iCal Calendar` widget.

### 🧩 Modular Drag-and-Drop Widget Layout
- **24 × 12 Grid Canvas:** Add, remove, drag, and 4-corner-resize widgets (`Clock & Date`, `Weather Hero`, `Weather Pill`, `Hebcal Schedule`, `iCal Calendar`, `Soundscapes`, `Display Controls`, and `Custom Note`) in `settings.html`, with contextual widget settings directly below the canvas.

---

## Quick Setup & Customization

1. Keep `index.html` and `settings.html` in the same folder.
2. Open `settings.html` in your browser to customize your location, `.ical` calendars, and drag-and-drop widget layout, then click **Save Settings** to save directly to your browser's `localStorage`.
3. Open `index.html` in the same browser (such as Amazon Silk on Echo Show, Safari, or Chrome) to load your saved settings and switch to full-screen mode.

---

## Data Sources & Dependencies
- **Weather & Air Quality:** [Open-Meteo API](https://open-meteo.com/) (free, no API key required)
- **Jewish Calendar & Zmanim:** [Hebcal REST API](https://www.hebcal.com/home/developer-apis) (free, no API key required)
- **Styling:** [Tailwind CSS CDN](https://tailwindcss.com/)
- **Web Audio Synthesis:** [Tone.js](https://tonejs.github.io/)