BREATHE IQ — Smart Air Quality & Gas Monitoring System

Files
- index.html
- style.css
- script.js

Run in Visual Studio Code
1. Keep all three files in the same folder.
2. Open the folder in Visual Studio Code.
3. Install the Live Server extension.
4. Right-click index.html and choose "Open with Live Server".
5. Register with full name, username, email, password and confirm password.
6. Sign in using the same email and password.

Sensor configuration
- MQ135 — retained
- MQ2 — retained
- MQ4 — retained
- MQ8 — retained
- MQ7 — removed throughout the website
- MQ6 — removed throughout the website
- DHT22 — replaces SHT31 for temperature and relative humidity

The dashboard's Complete Air Quality score now uses four MQ gas channels
(MQ135, MQ2, MQ4 and MQ8) together with DHT22 temperature and humidity.
The existing score display, colour ranges, cards, charts, navigation and
overall website styling are preserved.

Complete Air Quality score colour key
- 90–100 Excellent — Green (#16a34a)
- 75–89 Good — Lime (#84cc16)
- 50–74 Moderate — Yellow (#eab308)
- 25–49 Poor — Orange (#f97316)
- 0–24 Very Poor — Red (#ef4444)

Important limitations
- This is a front-end demonstration. Unless connected to ESP32 hardware or a
  real data API, the changing sensor values are simulated demo readings.
- DHT22 readings require actual DHT22 hardware integration to represent
  measured temperature and humidity.
- localStorage is browser/device-specific. Clearing browser data or using
  another device will not retain accounts.
- Passwords stored in localStorage are not secure for production.
- Forgot-password is a local demo and does not send an email or verify
  email ownership.
- Browser notifications and audio alarms work while the web app is running
  and permission/audio playback are available.
- A normal web page cannot keep reading sensors or sound alarms after the
  browser is fully closed.
- MQ sensor values and the composite score are not certified AQI measurements
  unless the sensors are calibrated and the algorithm is validated.
