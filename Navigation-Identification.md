Navigation Data
===============

`rinex-cli` accepts Navigation RINEX files.  
Loading Navigation RINEX along Observation RINEX will unlock `NAVI` compliancy.

When both of them are present, we also provide Orbital projections. This provides visualization of the SV attitudes during the navigation process.

When both SP3 and BRDC NAV are present, the residual analysis is possible.
Note that this also allows the Orbital projections and remove the need to provide Observation RINEX for that.

