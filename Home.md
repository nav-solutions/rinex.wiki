Welcome to the RINEX Wiki 👋 

# Wiki serie

This is a serie of tutorials to help you get started with our applications.  
We'll use _real world_ applications to demonstrate the capabilities of our toolkit.  

This serie focuses on applications and not the libraries themselves: 
if you're a developer, the online API are at your disposal.  

If you encounter any troubles reproducing one of the examples or would like
to participate or provide other examples, you can

- Open [a new Issue on Github.com](https://github.com/georust/rinex/issues)
- Open a Discussion
- Leave a message [on Discord](https://discord.gg/Fp2aape)

# Relevant topics

* GNSS and Navigation 🧭 
* Timing and Time transfer 🕙 🕐
* Radio communications 📡
* Atmosphere analysis 🌧️ 
* Open Data 💹 

## Following content

This wiki serie will explain what RINEX and GNSS data processing in general demands, we will focus
on navigation, positioning and timing applications. We will discuss SP3 and other high end products
that are typically required in precise and advanced applications.

Our examples usually work with GPS, Galileo and other possibly other constellations.

# Ecosystem

This toolbox would not be possible without the incredible ecosystem available to the Rust community :crab: :

- [Hifitime](https://github.com/nyx-space/hifitime) for advanced timing
- [Nyx Space](https://github.com/nyx-space/nyx) for navigation at the scale of the Solar system
- [RTK-rs](https://github.com/rtk-rs) a position solver
- [Geo](https://github.com/georust/geo) for geospatial structures and calculations
- [CGGTTS](https://github.com/gwbres/cggtts) for advanced clock comparison

# Getting started

- [Download or build the toolbox](./build-the-apps)
- [Load GNSS data into the toolbox](./file-loading)
- [Analyze your data](./Graph-Mode)
- [Evaluate the Quality of your data](Quality-Check)
- [Resolve Precise PVT solutions](./Positioning)
- [Resolve CGGTTS solutions (remote clock comparison)](./CGGTTS)
