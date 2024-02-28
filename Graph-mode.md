Graph Mode (-g)
===============

Graph mode, for the lack of a better term, is there to generate graphical views of the output products.

The typical use is RINEX record analysis. RINEX-Cli allows analyzing all supported types of RINEX files.

Graph mode is requested with `-g`. This mode has a lot of options, when unsure, do not hesitate to
use the command line helper:

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz -g -h
```

Options are sorted according to the type of files that have been loaded into the context. 

OBS RINEX visualizations
========================

When GNSS observations have been lodaed, you can request their visualization with `-o,--obs`.  

These files have tendency to be quite heavy, for demonstration purposes we will focus
only a few SV:

```bash
rinex-cli \
    -P G05,G15,G08 \ # reduce data quantity
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz -g -o
```

When observable visualization is requested, all contained observations will be depicted.  
In this example, Doppler shifts and received SSI are some of the available measurements:

<img src="https://github.com/georust/rinex/wiki/plots/doppler.png" width="600"/>
<img src="https://github.com/georust/rinex/wiki/plots/ssi.png" width="600"/>

If you applied a filter condition like `-P L1C` to retain only a specific observable, 
only this one is to be depicted. In our previous examples, we obtained all observables
but only from 3 vehicles.

Note that observable visualization also applies to Meteo sensors:

Differential Code Bias (DCB)
============================

Once OBS RINEX is loaded, we can also request DCB visualization, with `--dcb`:

```bash
rinex-cli \
    -P G05,G15,G08 \ # reduce data quantity
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz -g --dcb
```

DCB is rendered in a dedicated plot:

<img src="https://github.com/georust/rinex/wiki/plots/dcb.png" width="600"/>

Code Multi Path Bias (MP)
=========================

Once OBS RINEX is loaded, we can also request code Multipath (MP) bias visualization, with `--mp`:

```bash
rinex-cli \
    -P G05,G15,G08 \ # reduce data quantity
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz -g --mp
```

Code MP bias is rendered in a dedicated plot:

<img src="https://github.com/georust/rinex/wiki/plots/codemp.png" width="600"/>

GNSS signal combinations
========================

TODO

GNSS Navigation view
====================

TODO

Clock states
============

`--clk` allows visualizing SV clock states, usually described over radio broadcast
from a Navigation RINEX file, but it can also plot this information contained
in a Clock RINEX file or SP3 file. In this case, this operation is convenient and helps
seeing the micro difference between the broadcast message, and the post processed / refined
values.

```bash
rinex-cli \
    -f test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    -P GPS \
    -g --clk
```

Loading a Clock RINEX at the same time so we get the comparison

```bash
rinex-cli \
    -f test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    -P GPS \
    -g --clk
```

Atmospheric conditions
======================

TODO
