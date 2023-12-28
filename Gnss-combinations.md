GNSS signal combinations
========================

GNSS signal combinations are uterly important when processing GNSS signals in general.
Especially in precise point positioning.

The `Rinex` structure supports the formation of all GNSS combinations.  
`RINEX-Cli` allows their visualization. We also use them in QC analysis or when solving precise positions.

You can use `RINEX-Cli` and an Observation RINEX file to become more familiar with GNSS combinations and what they offer.

## Requirements

* `rinex-cli` (latest)
* 1 Observation RINEX file(or use this git repo)

## Geometry free (GF) combination

GF combination is defined as:

In graph mode, we can ask to visualize this combination once an Observation RINEX file is loaded:

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    -g --gf
```

The results are expressed as meters of delay (time delay bias on a position attempt), and you can see the value
is less than 10m, usually 1m.

## Melbourne Wübenna (MW) combination

The Melbourne Wübbena signal combination is the combination of Narrow lane code combination and Wide lan phase combination.  

In graph mode, we can plot it with `--mw`:

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    -g --mw
```
