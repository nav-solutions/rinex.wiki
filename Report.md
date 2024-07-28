Report Synthesis
================

GNSS data analysis and report synthesis is the main opmode supported by `rinex-cli`.
In fact, any other opmodes should be considered as subsidaries.

By default, `rinex-cli` will generate a complete report that depends
[on the provided Data](./File-Loading). This does not apply if you have selected
an operation that falls in the [File Operations](#Repor-Synthesis-Versus-File-Operations).
Any other opmodes will run in conjonction to the analysis and will enhance the synthesized report. One example of those would be [the ppp opmode](./Positioning).

The analysis report is similar to a teqc like report and will emphasize
everything that is required for precise navigation and other studies.

Report versus Input data
========================

It is possible to use `rinex-cli` to analyze RINEX, SP3 and CGGTTS files.  
The generated report automatically adapts to the provided input.  
Therefore, it possible for example to generate a report from SP3 data solely.

Similarities with `teqc`
========================

We share similarities with `teqc` which will prove convenient  
to advanced "teqc" users.  Among them:

* Quick GNSS filters (`-G`, `-R`, ...) still exist
* Similar position analysis and reporting
* Similar signals analysis and reporting

Differences with `teqc`
=======================

- Unlike teqc we are not limited to RINEX V2, V3 and V4 Observations
are fully supported.
- we do not support BINEX input data/files as of today.
- we do not report an average receiver position (code based positioning),
from partial post processed navigation, that teqc used as a context quality indicator.
Instead, we have a complete position solver (similar to rtklib), 
[which you can use to augment your analysis reports](./Positioning).
- we are not limited to L1/L2 signals
- we are not limited to GPS and Glonass
- we have no means to detect data duplicates as of today

Report synthesis versus File Operations
=======================================

File operations (like `tbin` or `diff`) are the only opmodes that will not generate
a report: they aim at generating data (either RINEX or other).

It is possible though, to invoke RINEX-Cli once again, on the output products
you have just generated. Refer to our [tutorials database](https://github.com/georust/tutorials) for more example.

Report synthesis and Workflow
=============================

In this example, we deploy rinex-cli and generate a report.
This is BRDC navigation context:

```bash
rinex-cli \
    --fp test_resources/CRNX/V3/MOJN00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/MOJN00DNK_R_20201770000_01D_MN.rnx.gz
```

Rerunning rinex-cli with similar setup, does not update the report, because it would
produce the exact same results:

```bash
rinex-cli \
    --fp test_resources/CRNX/V3/MOJN00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/MOJN00DNK_R_20201770000_01D_MN.rnx.gz
```

You can force report synthesis with `--force,-f` to change that, on any run:

```bash
rinex-cli \
    -f \
    --fp test_resources/CRNX/V3/MOJN00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/MOJN00DNK_R_20201770000_01D_MN.rnx.gz
```

When running a subsidary opmode, like ppp, that will generate a custom chapter,
only this chapter will be generated in case a previous report has been generated.

From previous example, if we requeste `ppp` opmode, only the new chapter is generated:

```bash
rinex-cli \
    --fp test_resources/CRNX/V3/MOJN00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/MOJN00DNK_R_20201770000_01D_MN.rnx.gz \
    --fp test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz \
    ppp
```

Refer to their other opmodes for specific examples:

- [Precise Point Positioning](./Positioning)
- [CGGTTS solutions](./CGGTTS)
- [File operations](./fops)

## Tutorials

Refer to the `tutorials/` folder that is shipped with the RINEX repo.  
All scripts that are named after GNSS stations, for example `tutorials/GAL/mojndnk.sh` will
generate a report and perform custom analysis.
