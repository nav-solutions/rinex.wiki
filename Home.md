Welcome to the RINEX Wiki 👋 
===========================

This Wiki is a serie of tutorials to help you get started with this GNSS ecosystem.  
These pages focus on high level applications and not the libraries themselves.  
The officiel docrs portal remains the main entry point for developpers who need a deeper knowledge
of existing objects and features.

If you encounter any troubles reproducing one of the examples or would like
to participate or provide other examples, you can

- Open [a new Issue on Github.com](https://github.com/georust/rinex/issues)
- Open a Discussion
- Leave a message [on Discord](https://discord.gg/Fp2aape)

## Relevant topics

* GNSS and Navigation 🧭 
* Timing and Time transfer 🕙 🕐
* Radio communications 📡
* Atmosphere analysis 🌧️ 
* Open Data 💹 

## Content 

We will discuss RINEX data processing and GNSS processing more broadly.   
The main application of RINEX data being post processed navigation, it is not the only one
and may apply to other fields like meteorological or atmospherical modeling.  
Our main application remains precise navigation, which is a demanding task and cannot be truly
performed with RINEX data solely (to this day).

The main application that the RINEX repo ships is `RINEX-Cli` which is growing as some sort of
Teqc/Glab/RTKlib combination. It can perform some of the things you can do with these software individually,
but is not and probably never will a real combination of them either. First because that is too broad,
secondly because our developments are driven by physical applications and not emulating existing tools.

Like TEQC or Glab, we have capacity to analyze and generate reports on GNSS datasets.  
Like RTKLib we integrate a complete position solver.

## Limitations

Our toolbox is currently focused on 1D contexts (single receiver) and does not differential processing (typically: RTK).  
This will developped in a near future. Some other limitations may still apply, refer to the RINEX front page.

# Ecosystem

This toolbox would not be possible without the incredible ecosystem that is available to Rust nowadays:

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
