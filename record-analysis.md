Record analysis: default opmode
===============================

`rinex-cli` will always analyze the record's content, unless this is bypassed
with either:

- `-p`: position solver only opmode
- `--qc-only`: QC only opmode


The analysis that the tool can perform depend on the context that you just loaded:

- Loading Observation data will enable analysis and visualization of raw
GNSS signals
- Loading Navigation data will enable analysis and visualization of broadcast
Ephemeris and the creation of a `Skyplot`
- Loading SP3 will enable analysis and visualization of SV Ephemeris
- Combining SP3 + NAV will enable the comparison of broadcast ephemeris
versus refined ephemeris
- Loading Meteo data will enable analysis and visualization of meteo sensors data
- Loading IONEX data will enable the projection of the TEC maps onto a World map

All plots are wrapped as HTML, by default the application will open the plots we just generated with your prefered web browser. 

If you operate `rinex-cli` in quiet mode (`-q`), this feature is turned off.

If you operate `rinex-cli` in no-graph mode (`--no-graph`), the HTML generation is bypassed, you're only left with analysis that can take place in the terminal.
