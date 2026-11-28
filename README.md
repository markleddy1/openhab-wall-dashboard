# openHAB wall dashboard

A single-file, touch-friendly dashboard for openHAB, designed for a 1920×1080 wall screen. It runs in any modern browser and talks straight to the openHAB REST API, with live updates over server-sent events. There is nothing to install apart from one HTML file.

![Home screen](screenshots/home.png)

## Features

- **Home overview** with an animated energy flow (solar, grid, home battery, EV), weather station, heating, lights, pool, EV and CCTV.
- **Energy and solar** screens with live figures, forecast, battery history and an oil tank chart.
- **Heating and hot water**: room set points with +/−, valve demand, boiler state, and animated hot water tanks that show when an immersion heater is on.
- **Lights** grouped by room, with brightness sliders for dimmers.
- **EV screen** (built for an MG4 via the SAIC MQTT gateway, but works with any car items): charge dial, tyre pressures, doors and windows, climate, map and charger stats.
- **Pool, water meters, hay steamer and cameras** screens, plus camera pop-ups that can be armed and disarmed from the dashboard.
- **Setup screen**: pick your own items from a searchable list. Green means linked, red means not found. Settings are saved in openHAB, so every screen shows the same layout.
- **Demo mode** with made-up data, so you can try it before linking anything.

## Quick start

1. Copy `dash.html` to your openHAB `html` folder, for example `/etc/openhab/html/dash.html`.
2. Open `http://<your-openhab>:8080/static/dash.html?demo` to see it with demo data.
3. Create a String item to hold the settings:
   ```
   String Dash_Config "Dashboard settings"
   ```
4. Open `http://<your-openhab>:8080/static/dash.html?setup` and map your own items. Press **Save**.

If commands are refused with a 401 error, create an API token in openHAB (Profile → API Tokens) and put it in `CONFIG.token` near the top of the file.

## Good to know

- The default settings in the file are from my own house, so most panels will show red until you map your items. Clear the items for things you don't have (a hay steamer is probably one of them!).
- Charts read from openHAB persistence, so an empty chart usually means that item isn't persisted.
- The car map uses OpenStreetMap tiles, so the screen needs internet access for that.
- Camera images use the ipcamera binding's snapshot URL (`/ipcamera/<thing-uid>/ipcamera.jpg`).
- Camera pop-ups are optional. They follow a String item (`HABPanel_Dashboard` by default) that your rules set to the camera's panel name, and a Switch item (`Dash_Camera_Popups`) that arms them.
- URL options: `?demo` (demo data), `?setup` (open Setup), `?v=2` (any number; skips the browser's saved copy after an update).
- For a kiosk, Chromium with `--kiosk` on a Raspberry Pi or a cheap thin client works well. On an Android tablet, use Fully Kiosk Browser.

## Tested with

openHAB (openHABian) on a Raspberry Pi, displayed on a 17" 1920×1080 touchscreen. Other resolutions work, but the layout is designed for 16:9.

## About

Built with a lot of help from Claude (Anthropic's AI assistant), iterating over many versions against my own setup. It's shared as-is in the hope it's useful. Questions and ideas are welcome on the openHAB community thread.

## Licence

MIT. Use it, change it, share it.
