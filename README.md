# Bango

A mobile-friendly, browser-first banjo learning and utility app. Open `index.html`
directly in a browser or serve the repository root with a static web server.

## Features

- Interactive fretboards for five-string, tenor, and plectrum banjos
- Tap fretboard notes to hear pitch-accurate plucked tones
- Open G, Double C, Sawmill, Open C, standard tenor, Irish tenor, and plectrum tunings
- Wood and modern fretboard styles, note highlighting, and sharp/flat spelling
- Selectable 12-, 17-, and 22-fret views
- Note-identification practice with a live score
- Microphone chromatic tuner and playable reference tones
- Local-device preference storage; no account required
- `icon.png` browser and home-screen icon with a web app manifest

Microphone tuning requires a supported browser and a secure context (HTTPS or
localhost). Reference tones and the fretboard work without microphone access.

## Customizing

- In `index.html`, edit the CSS variables near the top of the `<style>` block to
  change the shared background, text, accent, panel, and control colors.
- Edit the `presets` object near the start of the script to change instruments
  and tunings. Each tuning lists strings from highest pitch to lowest.
- The HTML sections and matching CSS/JavaScript are labeled with comments to
  make individual app components easier to find and adjust.
