Precise Positioning (-p)
========================

Precise positioning is one of the most major opmodes of RINEX-Cli.  

RINEX-Cli combines the [RINEX core library](https://docs.rs/rinex/latest/rinex/struct.Rinex.html) and the [RTK-rs position solver](https://docs.rs/gnss-rtk/latest/gnss_rtk/) to create a very efficient and powerful interface.

Post processed precise position is requested with `-p`.

Requirements
============

User interested in solving (precise) positions, must comply two requirements:

- provide the required input data (basically, form a correct context) for the desired algorithm
or solving strategy. PPP has more stringent requirements, while SPP will work with just GNSS signals observation
and orbital information (so basically one OBS and one NAV file).
- the provided data quality must comply with the targeted accuracy. High quality data is required for PPP
to truly work. Running SPP on high quality data will exhibit very performant result as well.
Poor quality of data will dramatically reduce the output accuracy you can reach.

To verify the quality of your context, the `-Q` [Quality Check opmode](./Quality-Check) is there.  

Output products
===============

The position solver generates several plots (in HTML) that represent the PVT solutions. 
The most important ones are the world map centered around the position and the receiver clock offset.  
PVT solutions are also wrapped as CSV to be easily exported to third party tools.

## Position speed vectors and projections

The solver has resolved positions that we compare to the user guess.

## Dilution of precision

TODO.

TODO: add illustration

## Receiver clock offset

Each solution contains the offset in seconds, between the receiver local "time" and the selected timescale.

TODO: add illustration

Toolbox limitations
===================

This ecosystem does not support Glonass Time and IRNSS Time correctly. 
You cannot resolve positions on these two systems correctly. 

Single Point Positioning
========================

So called [Single Point Positioning (SPP)](./SPP), which is kind of poorly named, is supported by this toolbox.  
We recommend becoming familiar with SPP prior moving to PPP, especially if you are new to precise positioning.

`RINEX-Cli` is preset to PPP by default, you can "downgrade" to SPP by combinding `--spp` to the `-p` opmode.

Precise Point Positioning
=========================

PPP is currently under development

## CGGTTS

`RINEX-Cli` can express PVT solutions as [CGGTTS files for remote clock comparison](./CGGTTS),
for so called "time transfer" technique.

