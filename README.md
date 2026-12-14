# Packet: Spot the Bot

A 3D browser game made for the *Machines That Speak* inquiry project (2026).

**Play it:** https://zoomyprodev.github.io/mts-inquiry/

You play a data packet crossing the internet. At each Verification Gate you pick which post, comment or video was made by AI, and the characters along the way explain research on social bots and AI-generated content. After the final level, the Results Vault shows the results of a real survey (24 participants), and the Course Connections room links those results to two course readings.

**Research question:** How accurately can people tell AI-generated social media posts from human ones, and what cues do they rely on?

## Controls

| Action | Keys |
| --- | --- |
| Move | WASD or arrow keys |
| Jump | Space |
| Interact | E |
| Look around | Drag with the mouse |
| Pause | Esc |

On touch screens, use the on-screen stick and buttons.

## How it's built

The game is one self-contained `index.html` file. It uses [three.js](https://threejs.org/) r128 loaded from a CDN. Lighting is baked once when each level loads, and textures, music and sound effects are all generated in the browser, so there are no other assets.

To run it locally, open `index.html` in a browser, or serve the folder with any static server (for example `python3 -m http.server`).
