Output products
===============

In `RNX2CGGTTS` we're interested in forming `CGGTTS` Tracks from PVT solutions.  
Like `RINEXCLI`, you can customize the location of your workspace with `-w`.  
Note that the default workspace is `rinex/WORKSPACE` in case it is not customized.  

In RNX2CGGTTS we process a single Navigation context: at least 1 observation file and 1 navigation file,
from a unique station and wrap it as CGGTTS. Therefore, we generate a single CGGTTS file per station into your workspace.  
The file follows the standard naming convetions.

For example, RNX2CGGTTS from the navigation context that we host: 

```bash
rnx2cggtts --spp -P GPS \
   -f ./test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
   -f ./test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.crx.gz \
   -f ./test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz

[INFO rnx2cggtts]: WORKSPACE/ESBC00DNK_R_20201770000_01D_30S_MO/GSEBC59.025 has been generated
```