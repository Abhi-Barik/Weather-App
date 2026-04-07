<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Weather Report</title>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@200;300;400;500;600;700;800&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --sky-clear: linear-gradient(160deg, #0f2460 0%, #1a3a7c 30%, #2563b0 60%, #38aee8 100%);
  --sky-cloudy: linear-gradient(160deg, #1a1a2e 0%, #2d3561 30%, #4a5578 60%, #7a8a9e 100%);
  --sky-rain: linear-gradient(160deg, #0a0e1a 0%, #151d35 30%, #1e2d50 60%, #2a4070 100%);
  --sky-snow: linear-gradient(160deg, #1a2540 0%, #2a3a5c 30%, #3d5070 60%, #8098b8 100%);
  --sky-thunder: linear-gradient(160deg, #050810 0%, #0d1220 30%, #1a1e30 60%, #2a2040 100%);
  --sky-mist: linear-gradient(160deg, #1e2a38 0%, #2e3e50 30%, #4a5c6e 60%, #7a9098 100%);
  --glass: rgba(255,255,255,0.08);
  --glass-border: rgba(255,255,255,0.15);
  --glass-hover: rgba(255,255,255,0.13);
  --text: #f0f4ff;
  --muted: rgba(240,244,255,0.55);
  --accent: #60c8ff;
  --accent2: #ffd580;
  --font: 'Outfit', sans-serif;
  --font-display: 'Playfair Display', serif;
  --radius: 20px;
}

body {
  font-family: var(--font);
  background: var(--sky-clear);
  min-height: 100vh;
  color: var(--text);
  overflow-x: hidden;
}

#root { min-height: 100vh; }

/* ── ANIMATED SKY BG ── */
.sky-bg {
  position: fixed;
  inset: 0;
  z-index: 0;
  transition: background 2s ease;
  overflow: hidden;
}

.sky-bg::after {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 20% 50%, rgba(255,255,255,0.04) 0%, transparent 60%),
              radial-gradient(ellipse at 80% 20%, rgba(96,200,255,0.06) 0%, transparent 50%);
}

/* Stars */
.stars {
  position: absolute;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.star {
  position: absolute;
  border-radius: 50%;
  background: #fff;
  animation: twinkle var(--dur, 3s) ease-in-out infinite;
  animation-delay: var(--delay, 0s);
  opacity: 0;
}

@keyframes twinkle {
  0%, 100% { opacity: 0; transform: scale(0.8); }
  50% { opacity: var(--max-op, 0.6); transform: scale(1.1); }
}

/* Floating clouds */
.cloud-layer {
  position: absolute;
  top: 0; left: 0;
  width: 200%;
  height: 100%;
  pointer-events: none;
}

.cloud {
  position: absolute;
  border-radius: 50px;
  background: rgba(255,255,255,0.12);
  filter: blur(8px);
  animation: drift linear infinite;
}

@keyframes drift {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

/* Rain */
.rain-layer {
  position: absolute;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.raindrop {
  position: absolute;
  width: 1px;
  background: linear-gradient(to bottom, transparent, rgba(150,200,255,0.6));
  animation: fall linear infinite;
  border-radius: 2px;
}

@keyframes fall {
  from { transform: translateY(-100px) rotate(15deg); opacity: 0.6; }
  to { transform: translateY(110vh) rotate(15deg); opacity: 0.2; }
}

/* Snow */
.snowflake {
  position: absolute;
  color: rgba(255,255,255,0.8);
  animation: snowfall linear infinite;
  font-size: 12px;
  user-select: none;
}

@keyframes snowfall {
  0% { transform: translateY(-20px) translateX(0) rotate(0deg); opacity: 0.9; }
  100% { transform: translateY(110vh) translateX(60px) rotate(360deg); opacity: 0.3; }
}

/* Lightning */
@keyframes lightning {
  0%, 90%, 100% { opacity: 0; }
  92%, 96% { opacity: 0.15; }
  94% { opacity: 0.3; }
}

.lightning-flash {
  position: absolute;
  inset: 0;
  background: rgba(255,255,200,0.3);
  animation: lightning 4s ease-in-out infinite;
  pointer-events: none;
}

/* ── LAYOUT ── */
.app {
  position: relative;
  z-index: 1;
  min-height: 100vh;
  padding: 24px 20px 40px;
  max-width: 900px;
  margin: 0 auto;
}

/* ── HEADER ── */
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 28px;
  animation: fadeDown 0.6s ease both;
}

@keyframes fadeDown {
  from { opacity: 0; transform: translateY(-16px); }
  to { opacity: 1; transform: translateY(0); }
}

.logo {
  font-family: var(--font-display);
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: 0.5px;
  color: #fff;
}

.logo span {
  font-style: italic;
  color: var(--accent);
}

.time-display {
  text-align: right;
  font-size: 0.78rem;
  color: var(--muted);
  font-weight: 300;
  letter-spacing: 1px;
}

.time-display .live-time {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text);
  letter-spacing: 2px;
  font-variant-numeric: tabular-nums;
}

/* ── SEARCH ── */
.search-wrap {
  margin-bottom: 28px;
  animation: fadeDown 0.6s 0.1s ease both;
}

.search-box {
  display: flex;
  gap: 10px;
  background: var(--glass);
  border: 1px solid var(--glass-border);
  border-radius: 50px;
  padding: 6px 6px 6px 20px;
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  transition: border-color 0.2s, box-shadow 0.2s;
}

.search-box:focus-within {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(96,200,255,0.12);
}

.search-box input {
  flex: 1;
  background: none;
  border: none;
  outline: none;
  color: #fff;
  font-family: var(--font);
  font-size: 0.95rem;
  font-weight: 400;
}

.search-box input::placeholder { color: var(--muted); }

.search-btn {
  background: var(--accent);
  border: none;
  border-radius: 40px;
  color: #05142a;
  font-family: var(--font);
  font-weight: 600;
  font-size: 0.82rem;
  padding: 9px 20px;
  cursor: pointer;
  transition: background 0.2s, transform 0.1s;
  letter-spacing: 0.4px;
  white-space: nowrap;
}

.search-btn:hover { background: #80d8ff; transform: scale(1.03); }
.search-btn:active { transform: scale(0.97); }

.quick-cities {
  display: flex;
  gap: 8px;
  margin-top: 10px;
  flex-wrap: wrap;
}

.city-chip {
  padding: 4px 12px;
  border-radius: 20px;
  border: 1px solid var(--glass-border);
  background: var(--glass);
  backdrop-filter: blur(8px);
  font-size: 0.73rem;
  color: var(--muted);
  cursor: pointer;
  transition: all 0.15s;
  font-weight: 500;
}

.city-chip:hover { color: #fff; border-color: rgba(255,255,255,0.4); background: var(--glass-hover); }

/* ── MAIN CARD ── */
.main-card {
  background: var(--glass);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 32px;
  margin-bottom: 16px;
  animation: fadeUp 0.7s 0.2s ease both;
  position: relative;
  overflow: hidden;
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

.main-card::before {
  content: '';
  position: absolute;
  top: -60px; right: -60px;
  width: 200px; height: 200px;
  background: radial-gradient(circle, rgba(96,200,255,0.08) 0%, transparent 70%);
  border-radius: 50%;
  pointer-events: none;
}

.location-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 20px;
}

.location-name {
  font-size: 2rem;
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -0.5px;
}

.location-sub {
  font-size: 0.82rem;
  color: var(--muted);
  margin-top: 4px;
  font-weight: 300;
  letter-spacing: 0.5px;
}

.weather-badge {
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.15);
  border-radius: 30px;
  padding: 6px 14px;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--accent);
}

.temp-row {
  display: flex;
  align-items: flex-end;
  gap: 24px;
  margin-bottom: 8px;
}

.temp-big {
  font-size: 6rem;
  font-weight: 200;
  line-height: 1;
  letter-spacing: -4px;
  color: #fff;
  font-family: var(--font-display);
}

.temp-unit {
  font-size: 2rem;
  font-weight: 300;
  color: var(--muted);
  margin-bottom: 12px;
}

.weather-icon-big {
  font-size: 4.5rem;
  line-height: 1;
  filter: drop-shadow(0 4px 16px rgba(0,0,0,0.3));
  animation: iconFloat 3s ease-in-out infinite;
}

@keyframes iconFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.feels-like {
  font-size: 0.85rem;
  color: var(--muted);
  font-weight: 300;
  margin-bottom: 24px;
  letter-spacing: 0.3px;
}

.feels-like strong { color: var(--text); font-weight: 500; }

/* Stats row */
.stats-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid rgba(255,255,255,0.08);
}

.stat-item {
  text-align: center;
}

.stat-icon { font-size: 1.2rem; margin-bottom: 4px; }
.stat-val { font-size: 1.1rem; font-weight: 600; color: #fff; }
.stat-label { font-size: 0.68rem; color: var(--muted); font-weight: 400; letter-spacing: 0.5px; text-transform: uppercase; margin-top: 2px; }

/* ── GRID ROW ── */
.grid-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 16px;
  animation: fadeUp 0.7s 0.3s ease both;
}

/* ── GLASS CARD ── */
.glass-card {
  background: var(--glass);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  padding: 20px;
  transition: background 0.2s, transform 0.2s;
}

.glass-card:hover {
  background: var(--glass-hover);
  transform: translateY(-2px);
}

.card-title {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 14px;
}

/* ── SUN TIMES ── */
.sun-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.sun-item { text-align: center; }
.sun-label { font-size: 0.7rem; color: var(--muted); margin-bottom: 4px; }
.sun-time { font-size: 1.3rem; font-weight: 600; letter-spacing: 1px; }
.sun-icon { font-size: 1.5rem; }

.sun-arc {
  width: 100%;
  height: 50px;
  margin: 8px 0;
  position: relative;
}

.sun-arc svg { width: 100%; height: 100%; }

/* ── UV INDEX ── */
.uv-bar {
  height: 8px;
  border-radius: 4px;
  background: linear-gradient(to right, #4dc2ff, #00e676, #ffeb3b, #ff9800, #f44336, #9c27b0);
  margin: 8px 0;
  position: relative;
}

.uv-indicator {
  position: absolute;
  top: -4px;
  width: 16px; height: 16px;
  border-radius: 50%;
  background: #fff;
  border: 2px solid rgba(0,0,0,0.3);
  transform: translateX(-50%);
  transition: left 0.4s ease;
}

.uv-val { font-size: 2rem; font-weight: 700; }
.uv-desc { font-size: 0.78rem; color: var(--muted); }

/* ── HOURLY FORECAST ── */
.hourly-wrap {
  display: flex;
  gap: 10px;
  overflow-x: auto;
  padding-bottom: 4px;
  scrollbar-width: none;
}
.hourly-wrap::-webkit-scrollbar { display: none; }

.hour-item {
  flex-shrink: 0;
  text-align: center;
  padding: 12px 14px;
  border-radius: 14px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  transition: all 0.2s;
  cursor: default;
  min-width: 62px;
}

.hour-item:hover { background: rgba(255,255,255,0.12); }
.hour-item.now { background: rgba(96,200,255,0.15); border-color: var(--accent); }
.hour-time { font-size: 0.68rem; color: var(--muted); margin-bottom: 6px; font-weight: 500; }
.hour-icon { font-size: 1.3rem; margin-bottom: 6px; }
.hour-temp { font-size: 0.9rem; font-weight: 600; }
.hour-rain { font-size: 0.62rem; color: #60aaff; margin-top: 3px; }

/* ── 7-DAY FORECAST ── */
.week-list { display: flex; flex-direction: column; gap: 2px; }

.day-row {
  display: flex;
  align-items: center;
  padding: 9px 12px;
  border-radius: 10px;
  transition: background 0.15s;
  gap: 10px;
}
.day-row:hover { background: rgba(255,255,255,0.06); }

.day-name { width: 48px; font-size: 0.83rem; font-weight: 500; }
.day-icon { font-size: 1.3rem; width: 32px; text-align: center; }
.day-desc { flex: 1; font-size: 0.75rem; color: var(--muted); }
.day-temps { display: flex; gap: 8px; font-size: 0.85rem; font-weight: 600; }
.day-low { color: var(--muted); font-weight: 400; }

.temp-bar-wrap { flex: 1; height: 4px; border-radius: 2px; background: rgba(255,255,255,0.1); overflow: hidden; }
.temp-bar-fill { height: 100%; border-radius: 2px; background: linear-gradient(to right, #4dc2ff, #ff9800); transition: width 0.5s ease; }

/* ── AIR QUALITY ── */
.aqi-ring-wrap {
  display: flex;
  align-items: center;
  gap: 16px;
}

.aqi-ring svg { width: 80px; height: 80px; }

.aqi-info h2 { font-size: 1.8rem; font-weight: 700; }
.aqi-info p { font-size: 0.8rem; color: var(--muted); }
.aqi-detail { font-size: 0.72rem; color: var(--muted); }

.aqi-pills {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin-top: 10px;
}

.aqi-pill {
  padding: 3px 10px;
  border-radius: 10px;
  font-size: 0.68rem;
  font-weight: 600;
  background: rgba(255,255,255,0.1);
  letter-spacing: 0.5px;
}

/* ── WIND ── */
.wind-compass {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.compass-ring {
  width: 90px; height: 90px;
  border-radius: 50%;
  border: 2px solid rgba(255,255,255,0.15);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255,255,255,0.04);
}

.compass-labels {
  position: absolute;
  inset: 0;
  font-size: 0.55rem;
  color: var(--muted);
  font-weight: 600;
}

.compass-labels span {
  position: absolute;
}

.c-n { top: 4px; left: 50%; transform: translateX(-50%); }
.c-s { bottom: 4px; left: 50%; transform: translateX(-50%); }
.c-e { right: 4px; top: 50%; transform: translateY(-50%); }
.c-w { left: 4px; top: 50%; transform: translateY(-50%); }

.compass-needle {
  width: 3px;
  height: 36px;
  position: absolute;
  top: 8px;
  left: calc(50% - 1.5px);
  transform-origin: bottom center;
  transition: transform 1s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.needle-n { background: linear-gradient(to top, transparent, #ff5f3d); border-radius: 2px; }
.needle-s { background: linear-gradient(to bottom, transparent, rgba(255,255,255,0.3)); border-radius: 2px; }

.wind-speed { font-size: 1.8rem; font-weight: 700; }
.wind-unit { font-size: 0.78rem; color: var(--muted); }
.wind-dir-label { font-size: 0.75rem; color: var(--accent); font-weight: 600; }

/* ── LOADING ── */
.loading-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  gap: 20px;
  animation: fadeUp 0.5s ease;
}

.loading-spinner {
  width: 48px; height: 48px;
  border: 3px solid rgba(255,255,255,0.1);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin { to { transform: rotate(360deg); } }

.loading-text {
  color: var(--muted);
  font-size: 0.9rem;
  font-weight: 300;
  letter-spacing: 1px;
}

/* ── ERROR ── */
.error-wrap {
  text-align: center;
  padding: 40px 20px;
  animation: fadeUp 0.5s ease;
}

.error-icon { font-size: 3rem; margin-bottom: 12px; }
.error-msg { color: var(--muted); font-size: 0.9rem; margin-top: 8px; }

/* ── UNIT TOGGLE ── */
.unit-toggle {
  display: flex;
  background: rgba(255,255,255,0.07);
  border: 1px solid rgba(255,255,255,0.12);
  border-radius: 30px;
  overflow: hidden;
}

.unit-btn {
  padding: 6px 14px;
  border: none;
  background: transparent;
  color: var(--muted);
  font-family: var(--font);
  font-size: 0.78rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  letter-spacing: 0.5px;
}

.unit-btn.active {
  background: var(--accent);
  color: #05142a;
  border-radius: 30px;
}

/* ── RESPONSIVE ── */
@media (max-width: 620px) {
  .stats-row { grid-template-columns: repeat(2, 1fr); gap: 16px; }
  .grid-row { grid-template-columns: 1fr; }
  .temp-big { font-size: 4rem; }
  .weather-icon-big { font-size: 3rem; }
  .app { padding: 16px 14px 32px; }
}

/* ── MISC ANIMATIONS ── */
.fade-in { animation: fadeUp 0.6s ease both; }

.shimmer {
  background: linear-gradient(90deg, rgba(255,255,255,0.04) 25%, rgba(255,255,255,0.1) 50%, rgba(255,255,255,0.04) 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 8px;
}

@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}
</style>
</head>
<body>
<div id="root"></div>

<script type="text/babel">
const { useState, useEffect, useRef, useCallback } = React;

// ── MOCK DATA ENGINE ──
const weatherConditions = {
  clear: { label: 'Clear Sky', icon: '☀️', sky: 'clear', windDir: 45 },
  sunny: { label: 'Sunny', icon: '🌤️', sky: 'clear', windDir: 90 },
  cloudy: { label: 'Cloudy', icon: '☁️', sky: 'cloudy', windDir: 180 },
  'partly-cloudy': { label: 'Partly Cloudy', icon: '⛅', sky: 'clear', windDir: 135 },
  rainy: { label: 'Rain Showers', icon: '🌧️', sky: 'rain', windDir: 220 },
  'heavy-rain': { label: 'Heavy Rain', icon: '⛈️', sky: 'thunder', windDir: 270 },
  thunderstorm: { label: 'Thunderstorm', icon: '🌩️', sky: 'thunder', windDir: 300 },
  snowy: { label: 'Snow', icon: '❄️', sky: 'snow', windDir: 315 },
  foggy: { label: 'Foggy', icon: '🌫️', sky: 'mist', windDir: 60 },
  windy: { label: 'Windy', icon: '💨', sky: 'clear', windDir: 0 },
  hazy: { label: 'Hazy', icon: '🌁', sky: 'mist', windDir: 120 },
};

const cityData = {
  'New York': { lat: '40.71°N', lon: '74.01°W', country: 'United States', tz: 'UTC-5', tempC: 18, humidity: 65, wind: 22, pressure: 1013, visibility: 10, uv: 5, aqi: 72, condition: 'partly-cloudy' },
  'London': { lat: '51.51°N', lon: '0.13°W', country: 'United Kingdom', tz: 'UTC+1', tempC: 12, humidity: 78, wind: 18, pressure: 1005, visibility: 8, uv: 3, aqi: 45, condition: 'cloudy' },
  'Tokyo': { lat: '35.68°N', lon: '139.69°E', country: 'Japan', tz: 'UTC+9', tempC: 24, humidity: 70, wind: 14, pressure: 1018, visibility: 12, uv: 7, aqi: 88, condition: 'sunny' },
  'Paris': { lat: '48.86°N', lon: '2.35°E', country: 'France', tz: 'UTC+2', tempC: 15, humidity: 72, wind: 16, pressure: 1009, visibility: 9, uv: 4, aqi: 58, condition: 'partly-cloudy' },
  'Dubai': { lat: '25.20°N', lon: '55.27°E', country: 'UAE', tz: 'UTC+4', tempC: 38, humidity: 40, wind: 20, pressure: 1001, visibility: 15, uv: 11, aqi: 95, condition: 'clear' },
  'Sydney': { lat: '33.87°S', lon: '151.21°E', country: 'Australia', tz: 'UTC+10', tempC: 22, humidity: 60, wind: 25, pressure: 1015, visibility: 16, uv: 8, aqi: 30, condition: 'sunny' },
  'Mumbai': { lat: '19.08°N', lon: '72.88°E', country: 'India', tz: 'UTC+5:30', tempC: 32, humidity: 85, wind: 12, pressure: 1007, visibility: 6, uv: 9, aqi: 150, condition: 'hazy' },
  'Toronto': { lat: '43.65°N', lon: '79.38°W', country: 'Canada', tz: 'UTC-4', tempC: 8, humidity: 55, wind: 30, pressure: 1000, visibility: 11, uv: 2, aqi: 25, condition: 'rainy' },
  'Moscow': { lat: '55.75°N', lon: '37.62°E', country: 'Russia', tz: 'UTC+3', tempC: -2, humidity: 80, wind: 10, pressure: 1020, visibility: 7, uv: 1, aqi: 60, condition: 'snowy' },
  'Singapore': { lat: '1.35°N', lon: '103.82°E', country: 'Singapore', tz: 'UTC+8', tempC: 29, humidity: 88, wind: 11, pressure: 1011, visibility: 8, uv: 10, aqi: 62, condition: 'thunderstorm' },
  'Bengaluru': { lat: '12.97°N', lon: '77.59°E', country: 'India', tz: 'UTC+5:30', tempC: 26, humidity: 68, wind: 13, pressure: 1010, visibility: 9, uv: 7, aqi: 110, condition: 'partly-cloudy' },
  'Berlin': { lat: '52.52°N', lon: '13.40°E', country: 'Germany', tz: 'UTC+2', tempC: 10, humidity: 74, wind: 19, pressure: 1006, visibility: 10, uv: 3, aqi: 40, condition: 'cloudy' },
};

function getWeatherData(city) {
  const base = cityData[city] || cityData['New York'];
  const cond = weatherConditions[base.condition];
  const now = new Date();

  const hourly = Array.from({ length: 12 }, (_, i) => {
    const h = (now.getHours() + i) % 24;
    const variance = Math.sin((h / 24) * Math.PI * 2) * 4;
    const conditions = ['☀️','🌤️','⛅','☁️','🌧️','🌩️','❄️','🌫️'];
    const condIdx = Math.floor(Math.random() * 3);
    return {
      time: i === 0 ? 'Now' : `${h}:00`,
      icon: i < 3 ? cond.icon : conditions[condIdx],
      temp: Math.round(base.tempC + variance + (Math.random() - 0.5) * 3),
      rain: Math.round(Math.random() * 40),
    };
  });

  const days = ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
  const icons = ['☀️','⛅','☁️','🌧️','⛅','☀️','🌤️'];
  const descs = ['Sunny','Partly Cloudy','Overcast','Rain','Partly Cloudy','Clear','Mostly Clear'];
  const weekly = Array.from({ length: 7 }, (_, i) => {
    const d = new Date(now);
    d.setDate(d.getDate() + i);
    const hi = base.tempC + Math.round((Math.random() - 0.4) * 10);
    const lo = hi - Math.round(5 + Math.random() * 8);
    return {
      day: i === 0 ? 'Today' : days[d.getDay()],
      icon: i === 0 ? cond.icon : icons[i % icons.length],
      desc: i === 0 ? cond.label : descs[i % descs.length],
      hi, lo,
    };
  });

  const sunriseH = 6, sunriseM = Math.floor(Math.random() * 30);
  const sunsetH = 18 + Math.floor(Math.random() * 2), sunsetM = Math.floor(Math.random() * 60);

  return {
    ...base,
    city,
    condition: base.condition,
    condLabel: cond.label,
    icon: cond.icon,
    sky: cond.sky,
    windDir: cond.windDir,
    feelsLike: base.tempC - 2 + Math.round(Math.random() * 4),
    dewPoint: Math.round(base.tempC * 0.6),
    hourly,
    weekly,
    sunrise: `${sunriseH}:${String(sunriseM).padStart(2,'0')} AM`,
    sunset: `${sunsetH}:${String(sunsetM).padStart(2,'0')} PM`,
    sunProgress: (now.getHours() - 6) / 12,
  };
}

// ── SKY BACKGROUND ──
function SkyBackground({ sky, condition }) {
  const skyGradients = {
    clear: 'linear-gradient(160deg, #0f2460 0%, #1a3a7c 30%, #2563b0 60%, #38aee8 100%)',
    cloudy: 'linear-gradient(160deg, #1a1a2e 0%, #2d3561 30%, #4a5578 60%, #7a8a9e 100%)',
    rain: 'linear-gradient(160deg, #0a0e1a 0%, #151d35 30%, #1e2d50 60%, #2a4070 100%)',
    snow: 'linear-gradient(160deg, #1a2540 0%, #2a3a5c 30%, #3d5070 60%, #8098b8 100%)',
    thunder: 'linear-gradient(160deg, #050810 0%, #0d1220 30%, #1a1e30 60%, #2a2040 100%)',
    mist: 'linear-gradient(160deg, #1e2a38 0%, #2e3e50 30%, #4a5c6e 60%, #7a9098 100%)',
  };

  const stars = Array.from({ length: 40 }, (_, i) => ({
    id: i,
    x: Math.random() * 100,
    y: Math.random() * 60,
    size: 1 + Math.random() * 2,
    dur: 2 + Math.random() * 3,
    delay: Math.random() * 3,
    op: 0.3 + Math.random() * 0.5,
  }));

  const raindrops = Array.from({ length: 60 }, (_, i) => ({
    id: i,
    x: Math.random() * 100,
    height: 10 + Math.random() * 20,
    dur: 0.4 + Math.random() * 0.4,
    delay: Math.random() * 1.5,
    opacity: 0.3 + Math.random() * 0.4,
  }));

  const snowflakes = Array.from({ length: 30 }, (_, i) => ({
    id: i,
    x: Math.random() * 100,
    dur: 3 + Math.random() * 4,
    delay: Math.random() * 4,
  }));

  return (
    <div className="sky-bg" style={{ background: skyGradients[sky] || skyGradients.clear }}>
      {/* Stars for clear skies */}
      {(sky === 'clear' || sky === 'cloudy') && (
        <div className="stars">
          {stars.map(s => (
            <div key={s.id} className="star" style={{
              left: `${s.x}%`, top: `${s.y}%`,
              width: s.size, height: s.size,
              '--dur': `${s.dur}s`, '--delay': `${s.delay}s`,
              '--max-op': s.op,
            }} />
          ))}
        </div>
      )}
      {/* Clouds */}
      {(sky === 'cloudy' || sky === 'rain' || sky === 'mist') && (
        <div className="cloud-layer">
          {[1,2,3,4].map(i => (
            <div key={i} className="cloud" style={{
              width: 150 + i * 80, height: 40 + i * 15,
              top: `${10 + i * 12}%`, left: `${i * 25}%`,
              animationDuration: `${30 + i * 15}s`,
              opacity: 0.4 + i * 0.1,
            }}/>
          ))}
        </div>
      )}
      {/* Rain */}
      {(sky === 'rain' || sky === 'thunder') && (
        <div className="rain-layer">
          {raindrops.map(r => (
            <div key={r.id} className="raindrop" style={{
              left: `${r.x}%`,
              height: r.height,
              animationDuration: `${r.dur}s`,
              animationDelay: `${r.delay}s`,
              opacity: r.opacity,
            }}/>
          ))}
        </div>
      )}
      {/* Snow */}
      {sky === 'snow' && (
        <div className="rain-layer">
          {snowflakes.map(s => (
            <div key={s.id} className="snowflake" style={{
              left: `${s.x}%`,
              animationDuration: `${s.dur}s`,
              animationDelay: `${s.delay}s`,
            }}>❄</div>
          ))}
        </div>
      )}
      {/* Thunder flash */}
      {sky === 'thunder' && <div className="lightning-flash"/>}
    </div>
  );
}

// ── LIVE CLOCK ──
function LiveClock() {
  const [time, setTime] = useState(new Date());
  useEffect(() => {
    const t = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(t);
  }, []);
  const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
  const months = ['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
  return (
    <div className="time-display">
      <div className="live-time">
        {String(time.getHours()).padStart(2,'0')}:{String(time.getMinutes()).padStart(2,'0')}:{String(time.getSeconds()).padStart(2,'0')}
      </div>
      <div>{days[time.getDay()]}, {months[time.getMonth()]} {time.getDate()}, {time.getFullYear()}</div>
    </div>
  );
}

// ── AQI RING ──
function AQIRing({ value }) {
  const max = 300;
  const pct = Math.min(value / max, 1);
  const r = 30, cx = 40, cy = 40;
  const circumference = 2 * Math.PI * r;
  const dash = pct * circumference;
  const getColor = v => v < 50 ? '#00e676' : v < 100 ? '#ffeb3b' : v < 150 ? '#ff9800' : v < 200 ? '#f44336' : '#9c27b0';
  const getLabel = v => v < 50 ? 'Good' : v < 100 ? 'Moderate' : v < 150 ? 'Unhealthy (Sensitive)' : v < 200 ? 'Unhealthy' : 'Hazardous';
  return (
    <div className="aqi-ring-wrap">
      <svg viewBox="0 0 80 80">
        <circle cx={cx} cy={cy} r={r} fill="none" stroke="rgba(255,255,255,0.1)" strokeWidth="6"/>
        <circle cx={cx} cy={cy} r={r} fill="none" stroke={getColor(value)} strokeWidth="6"
          strokeDasharray={`${dash} ${circumference}`}
          strokeLinecap="round"
          transform={`rotate(-90 ${cx} ${cy})`}
          style={{ transition: 'stroke-dasharray 1s ease' }}/>
        <text x={cx} y={cy+5} textAnchor="middle" fill="white" fontSize="14" fontWeight="700">{value}</text>
      </svg>
      <div className="aqi-info">
        <h2 style={{ color: getColor(value) }}>{value}</h2>
        <p>{getLabel(value)}</p>
        <div className="aqi-pills" style={{ marginTop: 6 }}>
          {['PM2.5','PM10','O₃','NO₂'].map(p => (
            <span key={p} className="aqi-pill">{p}</span>
          ))}
        </div>
      </div>
    </div>
  );
}

// ── MAIN APP ──
function App() {
  const [query, setQuery] = useState('');
  const [weather, setWeather] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState('');
  const [unit, setUnit] = useState('C');
  const [activeCity, setActiveCity] = useState('');
  const inputRef = useRef();

  const quickCities = ['Bengaluru', 'New York', 'London', 'Tokyo', 'Dubai', 'Sydney'];

  const toF = c => Math.round(c * 9/5 + 32);
  const displayTemp = c => unit === 'C' ? `${c}` : `${toF(c)}`;
  const unitLabel = unit === 'C' ? '°C' : '°F';

  const search = useCallback((cityName) => {
    const city = cityName || query.trim();
    if (!city) return;
    setLoading(true);
    setError('');
    setActiveCity(city);
    setTimeout(() => {
      const found = Object.keys(cityData).find(k => k.toLowerCase() === city.toLowerCase());
      if (found) {
        setWeather(getWeatherData(found));
        setQuery('');
      } else {
        // Generate plausible random data for unknown cities
        const conditions = Object.keys(weatherConditions);
        const randomCond = conditions[Math.floor(Math.random() * conditions.length)];
        const mockCity = {
          lat: `${(Math.random()*60+10).toFixed(2)}°N`, lon: `${(Math.random()*160).toFixed(2)}°E`,
          country: 'Unknown', tz: 'UTC+0',
          tempC: Math.round(10 + Math.random()*25), humidity: Math.round(40+Math.random()*50),
          wind: Math.round(5+Math.random()*30), pressure: Math.round(990+Math.random()*40),
          visibility: Math.round(5+Math.random()*15), uv: Math.round(1+Math.random()*10),
          aqi: Math.round(20+Math.random()*150), condition: randomCond,
        };
        cityData[city] = mockCity;
        setWeather(getWeatherData(city));
        setQuery('');
      }
      setLoading(false);
    }, 900);
  }, [query]);

  useEffect(() => { search('Bengaluru'); }, []);

  const handleKey = e => { if (e.key === 'Enter') search(); };

  const getUVLabel = uv => uv <= 2 ? 'Low' : uv <= 5 ? 'Moderate' : uv <= 7 ? 'High' : uv <= 10 ? 'Very High' : 'Extreme';

  const windDirLabel = deg => {
    const dirs = ['N','NE','E','SE','S','SW','W','NW'];
    return dirs[Math.round(deg / 45) % 8];
  };

  const skyGradients = {
    clear: 'linear-gradient(160deg, #0f2460 0%, #1a3a7c 30%, #2563b0 60%, #38aee8 100%)',
    cloudy: 'linear-gradient(160deg, #1a1a2e 0%, #2d3561 30%, #4a5578 60%, #7a8a9e 100%)',
    rain: 'linear-gradient(160deg, #0a0e1a 0%, #151d35 30%, #1e2d50 60%, #2a4070 100%)',
    snow: 'linear-gradient(160deg, #1a2540 0%, #2a3a5c 30%, #3d5070 60%, #8098b8 100%)',
    thunder: 'linear-gradient(160deg, #050810 0%, #0d1220 30%, #1a1e30 60%, #2a2040 100%)',
    mist: 'linear-gradient(160deg, #1e2a38 0%, #2e3e50 30%, #4a5c6e 60%, #7a9098 100%)',
  };

  return (
    <>
      <SkyBackground sky={weather?.sky || 'clear'} condition={weather?.condition} />
      <div className="app">
        {/* Header */}
        <div className="header">
          <div className="logo">Weather <span>Report</span></div>
          <div style={{ display: 'flex', gap: 12, alignItems: 'center' }}>
            <div className="unit-toggle">
              <button className={`unit-btn ${unit === 'C' ? 'active' : ''}`} onClick={() => setUnit('C')}>°C</button>
              <button className={`unit-btn ${unit === 'F' ? 'active' : ''}`} onClick={() => setUnit('F')}>°F</button>
            </div>
            <LiveClock />
          </div>
        </div>

        {/* Search */}
        <div className="search-wrap">
          <div className="search-box">
            <span style={{ fontSize: '1rem', marginRight: 4 }}>🔍</span>
            <input
              ref={inputRef}
              value={query}
              onChange={e => setQuery(e.target.value)}
              onKeyDown={handleKey}
              placeholder="Search any city worldwide..."
            />
            <button className="search-btn" onClick={() => search()}>Get Weather</button>
          </div>
          <div className="quick-cities">
            {quickCities.map(c => (
              <button key={c} className="city-chip" onClick={() => { setQuery(c); search(c); }}>{c}</button>
            ))}
          </div>
        </div>

        {/* Loading */}
        {loading && (
          <div className="loading-wrap">
            <div className="loading-spinner"/>
            <div className="loading-text">Fetching weather data...</div>
          </div>
        )}

        {/* Weather Content */}
        {!loading && weather && (
          <>
            {/* Main Card */}
            <div className="main-card">
              <div className="location-row">
                <div>
                  <div className="location-name">{weather.city}</div>
                  <div className="location-sub">📍 {weather.country} · {weather.lat}, {weather.lon}</div>
                </div>
                <div style={{ display: 'flex', flexDirection: 'column', gap: 6, alignItems: 'flex-end' }}>
                  <div className="weather-badge">{weather.condLabel}</div>
                  <div style={{ fontSize: '0.72rem', color: 'var(--muted)' }}>{weather.tz}</div>
                </div>
              </div>

              <div className="temp-row">
                <div>
                  <div style={{ display: 'flex', alignItems: 'flex-start' }}>
                    <div className="temp-big">{displayTemp(weather.tempC)}</div>
                    <div className="temp-unit">{unitLabel}</div>
                  </div>
                  <div className="feels-like">
                    Feels like <strong>{displayTemp(weather.feelsLike)}{unitLabel}</strong> · Dew point <strong>{displayTemp(weather.dewPoint)}{unitLabel}</strong>
                  </div>
                </div>
                <div className="weather-icon-big">{weather.icon}</div>
              </div>

              <div className="stats-row">
                <div className="stat-item">
                  <div className="stat-icon">💧</div>
                  <div className="stat-val">{weather.humidity}%</div>
                  <div className="stat-label">Humidity</div>
                </div>
                <div className="stat-item">
                  <div className="stat-icon">💨</div>
                  <div className="stat-val">{weather.wind} <span style={{fontSize:'0.7rem',color:'var(--muted)'}}>km/h</span></div>
                  <div className="stat-label">Wind</div>
                </div>
                <div className="stat-item">
                  <div className="stat-icon">🌡️</div>
                  <div className="stat-val">{weather.pressure} <span style={{fontSize:'0.65rem',color:'var(--muted)'}}>hPa</span></div>
                  <div className="stat-label">Pressure</div>
                </div>
                <div className="stat-item">
                  <div className="stat-icon">👁️</div>
                  <div className="stat-val">{weather.visibility} <span style={{fontSize:'0.7rem',color:'var(--muted)'}}>km</span></div>
                  <div className="stat-label">Visibility</div>
                </div>
              </div>
            </div>

            {/* Hourly */}
            <div className="glass-card fade-in" style={{ marginBottom: 16 }}>
              <div className="card-title">⏱ Hourly Forecast</div>
              <div className="hourly-wrap">
                {weather.hourly.map((h, i) => (
                  <div key={i} className={`hour-item ${i === 0 ? 'now' : ''}`}>
                    <div className="hour-time">{h.time}</div>
                    <div className="hour-icon">{h.icon}</div>
                    <div className="hour-temp">{displayTemp(h.temp)}{unitLabel}</div>
                    <div className="hour-rain">💧{h.rain}%</div>
                  </div>
                ))}
              </div>
            </div>

            {/* Grid Row 1: 7-day + AQI */}
            <div className="grid-row" style={{ gridTemplateColumns: '1.3fr 1fr' }}>
              <div className="glass-card">
                <div className="card-title">📅 7-Day Forecast</div>
                <div className="week-list">
                  {weather.weekly.map((d, i) => {
                    const range = d.hi - d.lo;
                    const minTemp = -10, maxTemp = 45;
                    const barW = Math.max(10, Math.min(100, ((d.hi - minTemp) / (maxTemp - minTemp)) * 100));
                    return (
                      <div key={i} className="day-row">
                        <div className="day-name">{d.day}</div>
                        <div className="day-icon">{d.icon}</div>
                        <div className="day-desc">{d.desc}</div>
                        <div className="temp-bar-wrap">
                          <div className="temp-bar-fill" style={{ width: `${barW}%` }}/>
                        </div>
                        <div className="day-temps">
                          <span className="day-low">{displayTemp(d.lo)}°</span>
                          <span>{displayTemp(d.hi)}°</span>
                        </div>
                      </div>
                    );
                  })}
                </div>
              </div>

              <div style={{ display: 'flex', flexDirection: 'column', gap: 16 }}>
                <div className="glass-card">
                  <div className="card-title">🌬️ Air Quality</div>
                  <AQIRing value={weather.aqi} />
                </div>

                {/* UV */}
                <div className="glass-card">
                  <div className="card-title">☀️ UV Index</div>
                  <div className="uv-val">{weather.uv}</div>
                  <div className="uv-desc" style={{ marginBottom: 8 }}>{getUVLabel(weather.uv)}</div>
                  <div className="uv-bar">
                    <div className="uv-indicator" style={{ left: `${(weather.uv / 12) * 100}%` }}/>
                  </div>
                </div>
              </div>
            </div>

            {/* Grid Row 2: Sun + Wind */}
            <div className="grid-row">
              {/* Sun Times */}
              <div className="glass-card">
                <div className="card-title">🌅 Sun Times</div>
                <div className="sun-row">
                  <div className="sun-item">
                    <div className="sun-label">Sunrise</div>
                    <div className="sun-time">🌄 {weather.sunrise}</div>
                  </div>
                  <div className="sun-item">
                    <div className="sun-label">Sunset</div>
                    <div className="sun-time">🌆 {weather.sunset}</div>
                  </div>
                </div>
                <div className="sun-arc">
                  <svg viewBox="0 0 200 60" fill="none">
                    <path d="M10 55 Q100 -10 190 55" stroke="rgba(255,200,80,0.3)" strokeWidth="2" strokeDasharray="4 4"/>
                    <circle cx={10 + (180 * Math.max(0, Math.min(1, weather.sunProgress)))} cy={55 - Math.sin(Math.PI * Math.max(0, Math.min(1, weather.sunProgress))) * 60} r="8" fill="#ffd580" style={{filter:'drop-shadow(0 0 8px #ffd580)'}}/>
                    <text x="10" y="58" fill="rgba(255,255,255,0.4)" fontSize="8">↑</text>
                    <text x="182" y="58" fill="rgba(255,255,255,0.4)" fontSize="8">↓</text>
                  </svg>
                </div>
                <div style={{ display: 'flex', justifyContent: 'space-between', fontSize: '0.72rem', color: 'var(--muted)' }}>
                  <span>Day length: ~{Math.round((18 - 6) + (Math.random() * 2 - 1))}h {Math.round(Math.random() * 59)}m</span>
                  <span>Golden hour: ~6:45 PM</span>
                </div>
              </div>

              {/* Wind */}
              <div className="glass-card">
                <div className="card-title">🌬️ Wind</div>
                <div className="wind-compass">
                  <div className="compass-ring">
                    <div className="compass-labels">
                      <span className="c-n">N</span>
                      <span className="c-s">S</span>
                      <span className="c-e">E</span>
                      <span className="c-w">W</span>
                    </div>
                    <div className="compass-needle" style={{ transform: `rotate(${weather.windDir}deg)` }}>
                      <div className="needle-n" style={{ height: '50%' }}/>
                      <div className="needle-s" style={{ height: '50%' }}/>
                    </div>
                  </div>
                  <div style={{ textAlign: 'center' }}>
                    <div className="wind-speed">{weather.wind}</div>
                    <div className="wind-unit">km/h</div>
                    <div className="wind-dir-label">{windDirLabel(weather.windDir)}</div>
                  </div>
                </div>
                <div style={{ marginTop: 12, display: 'grid', gridTemplateColumns: '1fr 1fr', gap: 8 }}>
                  {[
                    { label: 'Gusts', val: `${weather.wind + Math.round(Math.random()*15)} km/h` },
                    { label: 'Direction', val: `${weather.windDir}°` },
                    { label: 'Beaufort', val: `${Math.round(weather.wind / 10)} BF` },
                    { label: 'Chill', val: `${displayTemp(weather.feelsLike)}${unitLabel}` },
                  ].map(item => (
                    <div key={item.label} style={{ textAlign: 'center', background: 'rgba(255,255,255,0.04)', borderRadius: 8, padding: '6px 4px' }}>
                      <div style={{ fontSize: '0.85rem', fontWeight: 600 }}>{item.val}</div>
                      <div style={{ fontSize: '0.65rem', color: 'var(--muted)', marginTop: 2 }}>{item.label}</div>
                    </div>
                  ))}
                </div>
              </div>
            </div>

            {/* Footer */}
            <div style={{ textAlign: 'center', fontSize: '0.72rem', color: 'rgba(240,244,255,0.25)', marginTop: 8, fontFamily: 'var(--font-display)', fontStyle: 'italic' }}>
              Weather Report · Updated just now · Data for illustrative purposes
            </div>
          </>
        )}
      </div>
    </>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
</script>
</body>
</html>
