Quality Check Examples
======================

Requirements:

* `rinex-cli` (latest)
* git repo

We'll use realistic RINEX files that we host on this repo to demonstrate
how to generate a QC report.

The QC is here to analyze data quality prior precise positioning.  
Currenty it makes no sense generating a QC report without Observation RINEX.

## Basic report

To generate a report, load an Observation RINEX file and request the report generation

```bash
rinex-cli \
    -f test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    -Q
```

Results:

```bash
[2023-12-28T17:16:15Z TRACE rinex::context] loaded observations "test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz"
[2023-12-28T17:16:15Z INFO  rinex_cli::cli] session workspace is "WORKSPACE/ESBC00DNK_R_20201770000_01D_30S_MO"
[2023-12-28T17:16:15Z INFO  rinex_cli::cli] position defined in dataset: (3582105.291, 532589.7313, 5232754.8054) [ECEF] (lat=0.96855°, lon=0.14760°
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] using default QC configuration: QcOpts {
        classification: GNSS,
        min_snr_db: 20.0,
        elev_mask: None,
        gap_tolerance: None,
        ground_position: None,
        clock_drift_window: Duration {
            centuries: 0,
            nanoseconds: 3600000000000,
        },
    }
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] Classification method : GNSS
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] Reference position    : None
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] Minimal SNR           : 20.0
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] Elevation mask        : None
[2023-12-28T17:16:15Z INFO  rinex_cli::qc] Sampling gap tolerance: None
[2023-12-28T17:16:17Z INFO  rinex_cli::qc] QC report "WORKSPACE/ESBC00DNK_R_20201770000_01D_30S_MO/QC.html" has been generated
```

Our tools will always let you know what kind of data has been generated,
and where you can find it.

Here, the workspace was not specified, therefore a local folder was created.

If a default web browser is recognized, the QC report is automatically opened.  
This is turned off with `-q` (quiet) option.

Since no QC configuration was defined (default mode), we're told the default settings
are being used and we're shown what they are.

The classification is then the default one and we do not tolerate any gap in the GNSS observations.

## Report content

TODO

## QC Configuration

TODO

## Adding BRDC Navigation Files

TODO

## Adding Precise Orbits (SP3) 

TODO
