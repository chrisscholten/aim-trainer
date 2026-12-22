# Aim trainer

A 3D aim trainer that runs in the browser. Gold cubes appear in an open-air arena; shoot them before they escape. The more you hit, the faster new cubes spawn, and they shrink every 10 hits until stage 4.

## Play

Play online: https://chrisscholten.github.io/aim-trainer/

Open `index.html` in a browser (Chrome works best), or host it on any static web host. No build step and no server code: it is a single HTML file that loads Three.js and a web font from a CDN.

## Features

- First-person aiming with pointer lock and raw mouse input where the browser supports it
- Sensitivity matching for THE FINALS: enter your in-game sensitivity and DPI to get the same cm/360
- 360 test mode with a mouse-count meter and optional calibration
- Three difficulty levels (350 / 250 / 150 health); every escaped cube costs 25 health
- A 3-2-1 countdown before every round, which you can cancel
- No time limit: you play until your health runs out; a rainbow orb gives 75 health back when you shoot it
- Critical hits for shots near a cube's centre (×1.5 points), hitmarkers and floating damage numbers
- Time of day setting: play in the morning, by day, in the evening or at night
- Best score per level, a top 5 and a ranked list of all your rounds, stored in your browser

## Controls

- Mouse: aim · Left click: shoot · P: pause
- 360 test: R resets the counter, K calibrates after sliding the mouse exactly 10 cm

This is an unofficial fan project and is not affiliated with any game studio.
