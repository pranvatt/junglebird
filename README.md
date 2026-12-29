# Canopy — Rainforest Flight

A small, free browser flight game. It needs no account, backend, or build step. Flight statistics are stored in this browser's `localStorage` and are never sent anywhere.

## Run locally

Open a terminal in this folder and run:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`. A local web server is needed because the game uses JavaScript modules. The Three.js module is loaded from jsDelivr, and the display fonts are loaded from Google Fonts; those visual assets need an internet connection. The game code and stats remain local.

## Controls

- Click, tap, or press Space to flap.
- Press Escape or use the pause button to pause.
- Use the sound button to mute/unmute the synthesized game tones.
- Reset stats clears the locally stored record after confirmation.

## Notes

The rainforest, bird, bamboo, obstacles, water surface, and waterfall are generated procedurally with Three.js. The scene includes three-bone wing rigs plus per-feather procedural deformation, grain/bump bamboo maps, thin transmissive veined leaves, a mirrored-camera planar reflection pass with wave distortion and Fresnel weighting, and soft shader mist/light shafts. The water now uses a subdivided surface for visible vertex displacement, while the sky gradient and distant hills replace the flat dark backdrop. The animation clock no longer caps each frame to 0.04 seconds, which was slowing simulation time on slower frame rates; reflection rendering is limited to 30 updates per second to reduce GPU load. These are lightweight approximations: the bird is not a professionally authored animal rig, leaf transmission is not a full subsurface-scattering model, and the light shafts are layered shader geometry rather than volumetric ray marching. Water shading is not a full fluid simulation. Stats persist on the current browser profile only.
