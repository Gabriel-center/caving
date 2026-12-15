# Caving

A mobile-friendly player that plays one song as a round: several copies of the track stacked on top of each other, each starting N bars after the previous one.

Open `index.html` (or the GitHub Pages site) and load an audio file. The file is cached on your device. If a `song.mp3` sits next to `index.html`, it loads automatically.

- **Layers**: how many copies play (1–8)
- **Bars apart**: gap between layers (default 4)
- **Tempo**: detected automatically; fine-tune with ±0.1, tap tempo, ÷2/×2
- Scrub the full session on the timeline, skip ±1/±4 bars, tap a layer number to mute it
