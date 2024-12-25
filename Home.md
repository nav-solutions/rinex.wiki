RINEx Wiki pages
================

The GeoRust RINEx toolbox is a broad space of tools, mostly related to
RINEx and SP3 files post processing. To reach out to the team, you can

- Open [a new Issue on Github.com](https://github.com/georust/rinex/issues)
- Open a [Discussion on Github.com](https://github.com/georust/rinex/discussions)
- Leave a message [on Discord](https://discord.gg/Fp2aape)

The following pages are an introduction to our toolbox, it mostly
teaches what it can do and what it cannot do. After reading
this introduction, you will have to move on to our 
[Tutorials](https://github.com/georust/rinex/tree/main/tutorials) for
detailed examples.

This wiki and the tutorials serie focus on the applications and not the libraries themselves.
If you are a developper, after being confident using the toolbox, you can look at

- The README in each libraries, that explain some of the inner workings
- The `docsrs` (official) API
- The `Developper` section of the Tutorials

## Open Data 💹 

The GeoRust repo is fully open source and is shipped under `MIT` and `Apache-2` licenses.  
It is self sustainable workspace that comes with a variety of data, that serve two purposes.
They are our test resources and allow us to create a very robust ecosystem.
And they allow illustrating our tools with a self sustained examples.

You can access all of the code and figure all the inner workings.
Yet we encourage contributions a lot, because it is the only way
for this toolbox to actually work correctly.

Once you have downloaded the repo, you can reproduce any examples provided,
because all required data is shipped with the repo itself!

## Relevant topics

Our tools naturally offer what the filesets we support have to offer.
The topics go beyond positioning and vary a lot:

* GNSS and Navigation 🧭 
  - navigation is obviously the main application of GNSS.
  RINEx and SP3 being a "snapshot" of the conditions, they allow
  post processed (_a posteriori_) navigation.
  - Precise navigation has been a trending topic for many years.
  It is possible to perform precise navigation under certain conditions
  using these tools

* Timing and Time transfer 🕙 🕐
  - timing is the key element of GNSS navigation. The general users
  may be interested in studying their local clocks by means of GNSS.
  Agencies and professional teams may be interested in analyzing the constellation itself.
  - Time transfer is possible by using some special options of the toolbox.
  It allows comparing remote clocks through GNSS.

* Radio communications 📡
  - GNSS navigation is based on radio signals modulation,
  some of these concept may be discussed here.
  - Precise navigation requires modern signals to be received,
  decoded and processed. Most of our tools use GNSS filesets, so
  the decoding has already been done for us, and we place ourselves at a
  higher level.

* Atmosphere and Meteo 🌧️ 
  - The atmospherical conditions impact the navigation process and GNSS processing.
  Most people are interested by cancelling its impact, usually in the precise navigation
  scenario. 
  - A side application is the actual atmosphere and meteorological (by means of Troposphere)
  analysis by means of GNSS. 
  - The IONEx special format is supported and offers projection of the Ionosphere state

## Applications

Our main application is `rinex-cli` and is delivered when building the repo or installed by
`Cargo` officially.

It is a command line application: although a GUI is on the roadmap,
we're still focused on actuall GNSS processing. If you are interested in seeing it happen
sooner, simply reach out to us and join the effort.

`rinex-cli` generates either new filesets or a geodetic report. We often times
refer to it as the _Output Product_, as opposed to your _Input Product(s)_. 
This application has grown as some kind of ANUBIS/RTKLib/TEQc combination, because
it integrates a complete position solver (like RTKLib), it allows file operations (like TEQc)
and can generate a geodetic report (like ANUBIS).

It is not our objective to recreate all of these tools, for the simple reason
that it would be impossible. Yet, we will implement and expose all that our internal libraries
have to offer, which means _a lot_. For that reason, `rinex-cli` may grow as a single tool
that is simpler to operate and may cover fulfill several requirement.
One key element that we will try to preserve, is simple interfacing and configuration files.

## Ecosystem 💹 

This toolbox would not be possible without the incredible ecosystem available to the Rust community:

- [Hifitime](https://github.com/nyx-space/hifitime) for advanced timing
- [ANISE](https://github.com/nyx-space/anise) for orbital calculations
- [Nyx Space](https://github.com/nyx-space/nyx) for advanced navigation
- [RTK-rs](https://github.com/rtk-rs) for precise positioning
- [Geo](https://github.com/georust/geo) for geometry and geospatial calculations
- [CGGTTS](https://github.com/gwbres/cggtts) for common view tracking and analysis

# Getting started

- [Download or build the toolbox](./Build-the-apps)
- [Load GNSS data into the toolbox](./File-Loading)
- [Analysis report synthesis](./Report)
- [Evaluate the Quality of your data](Quality-Check)
- [Resolve Precise PVT solutions](./Positioning)
- [Resolve CGGTTS solutions (remote clock comparison)](./CGGTTS)
