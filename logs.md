RUST_LOG and embedded logger
============================

We use the rust logger to generate meaningful logs.

The logs by default are streamed to `stdout` but it can easily be redirected to a file.

The logger is controled by the `$RUST_LOG` environment variable.  
By default it is set to `info`.

You can either define it for that very run:

```bash
RUST_LOG=trace rinex-cli -f test_resources/NAV/V2/amel010.21g -i
```

or `export` it to the sensitivity you want.
