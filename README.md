<p align="center"><img src="img/hero.png" alt="KAUS GPS: 3D radio mapping on a phone" width="100%"></p>

# KAUS GPS

**An Android app that draws a 3D map of the radio signals around you while you walk, without relying on GPS.**

Indoors, or wherever GPS fails, a phone does not know where it is. KAUS GPS combines the phone's motion sensors with nearby Wi-Fi, Bluetooth and cell signals to rebuild your path and estimate where each signal comes from.

`Android` `Kotlin` `Jetpack Compose` `Sensor fusion` `Kalman filtering` `MATLAB`

![Mapping session on the phone](img/session.jpg)

*Real field test, November 15, 2026 (version 1.2, interface in Spanish). Third-party network names are hidden.*

## How it works

1. **You walk.** The app tracks your steps and heading, and listens to nearby radio signals.
2. **The app estimates.** It works out your path and the position of each source, with a margin of error for each one.
3. **You review.** You explore a 3D map on the phone and export the session to MATLAB, which repeats the calculation independently.

It also has a recovery mode that lets owners ask their own lost phone for its location.

| System check | Signal terrain in MATLAB |
| :---: | :---: |
| <img src="img/status.jpg" width="260" alt="System status screen"> | <img src="img/signal-terrain.png" width="520" alt="Signal terrain from a real session"> |
| First version, 1.0.0 | Real session. The white line is the walked path. |

*The area without color on the left of the chart was a display error in an early viewer, now fixed.*

## Results so far

| Test | Result | Type |
| --- | --- | :---: |
| App vs. independent MATLAB calculation, well-observed sources | 1.6 m median difference | Measured |
| Cell tower position, 4 km route | 32 m median error | Simulated |
| Phone position without GPS, using mapped towers | 30 m median error (42 m with steps only) | Simulated |

The first row compares two calculations, not the true position of the routers. Conditions, more tests and known failures are in [RESULTS.md](RESULTS.md). The map in the banner is a simulation.

## Status

In development, version 1.5.0 (December 2026). Cell tower positioning has only been tested in simulation. Next step: a 3 to 5 km field test with GPS as the reference.

## About this project

The idea started as [a hand-drawn sketch](img/sketch.jpg). I defined the requirements and design, directed the development version by version, and ran the field tests. The code was written with AI assistance (Claude).

This repository is a showcase. The source code is private. For a demo or collaboration, contact me through [my website](https://alberto-quinones.github.io).

© 2026 Alberto Quiñones, KAUS Aerial Systems Engineering S.A.C. All rights reserved.
