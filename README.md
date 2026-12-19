TRxPATEL AR

A single-file, browser-based 3D Augmented Reality tactical shooter and GPS laser-tag game built with Three.js, TensorFlow.js (COCO-SSD), PeerJS, and Tailwind CSS.

Features

Armory & Live 3D Showcase

Browse weapons across 7 categories: AR, SMG, Sniper, DMR, Shotgun, LMG, and Pistol.

Inspect rotating 3D weapon models with drag-to-rotate controls.

Customize weapons with 6 skins (Neon Cyber, Glacier Ice, Royal Gold, Crimson Fire, Light Plasma, Spec Ops) featuring procedural canvas textures.

AR Camera & Real-Time AI Detection

Uses the rear camera (getUserMedia) for live passthrough AR.

Runs TensorFlow.js + COCO-SSD (lite_mobilenet_v2) in real time to detect and lock onto human targets with bounding boxes, headshot zones, distance estimates, and HP bars.

Falls back smoothly to simulated mode when the camera or AI model is unavailable.

Multiplayer Room Lobby (PeerJS)

Create or join rooms using a shareable 6-character room code.

Peer-to-peer WebRTC networking via PeerJS with Free For All and Team Laser Tag (RED vs BLUE) modes.

Live GPS minimap radar showing heading and nearby players.

Combat & Controls

Full ADS support with category-appropriate optics (Iron Sight, Red Dot, Holographic, 2X, 3X, 4X, 6X, 8X, 15X).

Per-weapon 3D recoil physics, toggleable recoil intensity, muzzle flash, laser beam tracers, hitmarkers, and Web Audio API sound synthesis.

Optional gyroscope/compass look support (DeviceOrientationEvent) and automatic reload system.

Tech Stack

HTML5 / CSS3 / Vanilla JavaScript (single-file architecture)

Tailwind CSS (CDN)

Three.js (r128) — 3D weapon models, lighting, and AR overlays

TensorFlow.js (4.10.0) & COCO-SSD (2.2.3) — real-time person detection

PeerJS (1.5.4) — WebRTC multiplayer rooms

Web Audio API — procedural gunfire, reload, and UI sounds

Getting Started

Rename ar_battleground_3d (1).html to index.html.

Deploy it to any HTTPS static host (such as GitHub Pages, Netlify, or Vercel).

Open the live https:// link on a mobile browser, grant Camera and GPS permissions, select your loadout, and create or join a room.

Note: Modern browsers require HTTPS (or localhost) to access the rear camera, GPS geolocation, and iOS gyroscope/orientation sensors.

Disclaimer & Safety

This project is intended strictly as a laser-tag / augmented reality game using your phone browser. When playing outdoors or in public spaces:

Always stay aware of your surroundings and traffic.

Do not trespass or play in unsafe areas.

Only share room codes with people you trust.
