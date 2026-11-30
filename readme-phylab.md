# Phylab

A physics lab companion for Kerala Polytechnic students (Engineering Physics). It guides each experiment: what to do, what to read and exactly how to calculate.

**Live:** https://nikhil-d-crypto.github.io/physics-lab/

## Features

- Experiments including vernier calipers, screw gauge, moment bar and flywheel
- A lab-record page for each experiment: aim, apparatus, theory and formula
- Interactive simulation with sliders, where the picture and the working change together
- Record and calculate table: enter readings and see results, with a result check
- "Fill sample data" for a full worked run, clearly marked as sample data, and "Clear" to remove it
- Worked examples
- Light and dark themes
- Installable web app with offline support

## Built with

Plain HTML, CSS and JavaScript. A web app manifest, a service worker and an offline page provide the offline support. Hosted on GitHub Pages. No build step.

## Run it locally

Open `index.html` in a browser. To try the offline features, serve the folder over localhost (for example `python -m http.server`) because service workers need a secure context.

Part of [NIKHIL K's portfolio](https://nikhil-d-crypto.github.io/).
