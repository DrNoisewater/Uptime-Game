# Uptime: Closet to Cloud

A browser 3D tycoon game: start with one Raspberry Pi in a hall closet and grow it into a data center, relive AI history in your own lab, and push into the future.

## Run it

It's a single file: `index.html`. Open it in a modern browser, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000. Three.js (r170) loads from a CDN at startup (jsDelivr, with unpkg and cdnjs as fallbacks), so you need an internet connection.

Works with GitHub Pages as is: push to a repo and enable Pages on the root.

## What's in it

- 5 locations: Closet, Basement, Garage, Colocation Cage, Data Center
- Heat, power, network, noise (household tolerance), uptime and rent simulation
- 19 machines from a Raspberry Pi to AI accelerator pods and a quantum processor
- Location upgrades, contracts (Easy / Standard / Risky), random events
- Circuit-board tech tree (35 nodes, 6 eras) paid with tech points
- AI Lab: a 17-step AI history timeline from the 1958 perceptron to recursive self-improvement
- 20 Grand Challenges: breakthroughs plus famous open math problems, including the Millennium Prize problems
- Controversies with choices once your lab reaches the chat era
- Saves to localStorage (key `uptime-c2c-v2`), with autosave every 10 s and offline earnings

## Controls

- Tap or click a glowing outline to install hardware; tap a machine to manage it
- Drag to orbit, pinch or scroll to zoom, two fingers or right-drag to pan
- Space pauses on desktop; the menu (top left) has pause, save, exit and reset

## Version

v0.3 (December 2026)
