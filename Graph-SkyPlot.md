Sky Plot
========

A Sky Plot is the projection of orbiting SV on a compass.  
`RINEX-Cli` can draw such a plot if orbital information was provided by means of at least one Navigation RINEX file:

```bash
./target/release/rinex-cli \
   -f test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
   -f test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz \
   -P G05,G08,G15,G16,G31 \ # reduce quantity of SV
   -g --sky
```

RINEX-Cli can also draw high precision Orbital information wrapped in an [SP3](./SP3) file, as a skyplot:

```bash
./target/release/rinex-cli \
   -f test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz \
   -P G05,G08,G15,G16,G31 \ # reduce quantity of SV
   -g --sky
```


# Next step

- [Other types or Orbital projections](./Graph-Orbit)
- [Clock state projection](./Graph-Clock)