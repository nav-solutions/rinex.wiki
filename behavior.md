Command Line and App. Behavior
==============================

Fundammental rules:

1. The application cannot deploy without [at least 1 input file being loaded](./Load-data).
2. Opmodes are exclusive, you select one per run. You need another run for a different operation.
This is easily dealt with scripting (follow this wiki and our script repo for example).

## Flag (Options) ordering

Default flags like [-f for data loading](./Load-data) or [-P for preprocessor](./Preprocessor), 
apply to all opmodes and come first (prior selecting an opmode).

Example:

```bash
# Invalid: no data to analyze
./target/release/rinex-cli

# Invalid: one opmode selected, no data to analyze
./target/release/rinex-cli -p

# Valid QC mode
./target/release/rinex-cli \
    -f test_resources/CRNX/V3/ESCBDNK00 
    qc

# Valid QC with -P custom filter (see related section)
./target/release/rinex-cli \
    -P Gal \
    -f test_resources/CRNX/V3/ESCBDNK00 \
    qc

# flags order never matter
./target/release/rinex-cli \
    -f test_resources/CRNX/V3/ESCBDNK00 \
    -P Gal \
    qc

```

## Opmode flags

Opmode customization is done by adding more flags, _after_ opmode selection.  
Different opmodes come with different command line options.  

```bash
# Invalid survey mode (post processed positioning):
# Standard flags should come first, not after the opmode,
# and survey mode does not have a -P flag.
./target/release/rinex-cli \
   survey \
   -P Gal \

# valid survey mode with custom config
./target/release/rinex-cli \
   -P Gal \
   -f test_resources/CRNX/V3/ESCBDNK00 \
   survey \
   -c config/survey/cpp_kf.json
```

Since opmodes are exclusive, it is totally fine to have similar flags, with different behavior.  
One example would be `--config,-c` that we use to pass configuration files to complex opmodes:

```bash
# QC also has a --config,-c flag, like surveying
./target/release/rinex-cli \
   -P Gal \
   -f test_resources/CRNX/V3/ESCBDNK00 \
   qc \
   -c config/qc/advanced.json
```
