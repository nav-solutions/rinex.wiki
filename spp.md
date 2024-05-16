Single Point Positioning (SPP)
==============================

SPP is the "simplest" resolution method, it requires observation of Pseudo Range (PR) code on a single signal.  
Since it does take the signal phase into account, it is roughly x100 less accurate than PPP.  
It is the easier strategy to comply with, because it only requires a single signal.  
Our framework will elect the best candidate within the preset criteria, and standard RINEX observation
most of the time allows one solution per Epoch (unless you use stringent criteria).

By taking advantage of our framework, like tuning the configuration script and providing high quality data,
you can reach very good results with this simple strategy. 

## SPP versus PPP

- Single carrier method: need to gather fewer signals
- Providing L2 or L5 observations will enable more candidates but will not improve overall performances
- Phase observation is not required: we're most likely capable to resolve for every single Epoch.
This means more accumulation in the navigation filter, but we also start farther from truth.
- No Ionosphere contribution cancellation, its impact can only be modeled
- Troposphere is modeled, but we will soon have the ability to inject it in a Kalman filter (if Navigation filter is set to Kalman), which is typically implied in PPP strategy
- Precise products like SP3 and Clock RINEX are originally not intended to be loaded, but you can provide them and directly reach more accurate solutions

## Basic SPP using GPS

By providing good quality data and PPP compliant format, it is possible to obtain very good results, while still
using a code based resolution method.

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    -f test_resources/CLK/V3/GRG0MGXFIN_20201770000_01D_30S_CLK.CLK.gz \
    -f test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    -f test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz \
    -P GPS \
    -p -c rinex-cli/config/rtk/gpst_spp_basic.json \
    | tee logs.txt
```

### Basic SPP using Galileo

Working with Galileo gives directly x10 better results

```bash
cat conf.json

rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    -f test_resources/CLK/V3/GRG0MGXFIN_20201770000_01D_30S_CLK.CLK.gz \
    -f test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    -f test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz \
    -P GAL \
    -p -c conf.json \
    | tee logs.txt
```

## What's next

- Move on to [Code Based PPP (CPP)](./CPP) and obtain similar results without Ionosphere modeling
- Add [the CGGTTS option](./SPP-CGGTTS) to convert the previous example to CGGTTS
- Move on to [Precise Point Positioning (PPP)](./PPP) for the best PVT solutions results
