Graph Mode (-g)
===============

Graph mode, for the lack of a better term, is an entry point to visualize the context loaded into the toolbox.
This mode is typically used for in-depth analysis of the provided context.
The toolbox provides several visualization, spanning a broad range of applications.  
This mode is also very helpful to fine tune the precise position solving.

Graph mode is requested with `-g`. Since it has several options, do not hesitate to refer to its own help menu:

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz -g -h
```

Available options depend on the data that was provided

- [GNSS Carrier view](Graph-Observation)
- [Meteo sensor data](Graph-Meteo)
- [Orbital attitude projections](Graph-Orbit)
- [Clock state visualization](Graph-Clock)
