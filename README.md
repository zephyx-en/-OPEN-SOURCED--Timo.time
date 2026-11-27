# [OPEN-SOURCED VERSION ] Timo.time

A calm, minimal focus timer that runs in your browser. Pick a length, settle in, and take things one session at a time.

No framework, no build step, no install: just plain HTML, CSS and JavaScript.

## Features

- **Quick presets and custom time:** 5, 10, 15, 20, 25 or 30 minutes, or type your own time as `mm:ss`.
- **Progress ring:** a ring around the clock fills as your session goes by.
- **Timer styles:** Classic digital, Flip counter, Minimal and Soft glow.
- **Themes and fonts:** a large collection of colour themes and font choices to make the timer yours.
- **Ambient sound:** Ambient drone, Soft chimes or a Lo-fi beat, or silence.
- **Screensaver clock:** a full-screen clock (Flip, Digital, Bold and Minimal styles) for when you step away, with a 24-hour option.
- **Optional extras:** show milliseconds, or fit the timer to the screen.
- **Local profile:** your name and preferences are saved on your own device.
- **Works offline:** once loaded, Timo.time keeps working without a connection (Unless page is reloaded)

## Run it

Timo.time is a static site, so there is nothing to build.

1. Clone or download this repository.
2. Serve the folder with any static file server, for example:

   ```bash
   python3 -m http.server 8000
   ```

3. Open `http://localhost:8000` in your browser.

You can also open `index.html` directly, but offline support needs the site to be served over `https://` or `localhost`.

## Project layout

| File | What it does |
| --- | --- |
| `index.html` | The app: markup, timer logic, themes and sounds |
| `styles.css` | Extra styling and animations |
| `app.js` | Small interface helpers |
| `service-worker.js` | Caches the app so it can run offline |

## Contributing

Ideas and fixes are welcome. Open an issue to talk through a change, or send a pull request with a short description of what it does and how you tested it.

## License

This project is open source under the **GNU General Public License (GPL)**. See the `LICENSE` file for the full text.

The **Timo.time** name, brand and anything confusingly similar to it are owned by **Doufus Studios** and are not covered by the open-source license. If you fork the project, please give your version its own name.
