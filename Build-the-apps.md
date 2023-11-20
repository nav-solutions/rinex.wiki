# Getting started : build the applications 🔨 

This Wiki tutorial expects you to have our latest binaries at your disposal.  

Once our auto builder is back and running, you can directly download our binaries from the latest Release portal
[here on Github](https://github.com/gwbres/rinex/releases).  
The following examples expect the applications to be accessible and located in your $PATH.

## Build workflow 🔨 

If you need to build the binaries yourself, here is the typical workflow that we use on Linux 🐧 

We recommend using the [rustup](https://rustup.rs/) toolchain manager, which is Linux and Win64 compatible.  
Rustup makes it particularly easy to maintain your rust environment up to date.   
Although we garantee a Minimal Supported Rust Version, a simple _rustup update_ makes life easier.

Start by updating your environment with

```bash
rustup update 
```

Download this repo with `git` and use `cargo` to build all applications (binaries). 

```bash
git clone https://github.com/georust/rinex
cd rinex
cargo build --all-features -r
```

It is important to build your binaries with the `release` (`-r`) flag.  
We will only host _released_ binaries also.

To summon our applications more easily, we put them into the systems `$PATH` on Linux and Mac with: 

```bash
export PATH=${PATH}:${PWD}/target/release
```

At this point, when we say `rinex-cli` in the tutorials to follow, the binaries we just built is expected to be called.  

Verify your setup with:

```bash
rinex-cli -h
```

All our apps accept the `-h` help menu, or will print their help menu when no flag is passed.

## List of apps

- `rinex-cli` the RINEX post processing tool
- `rnx2cggtts` RINEX context to CGGTTS formatter
- `crx2rnx` Compressed Observation RINEX to Observation RINEX converter

## Third party applications

Some examples may involve other applications (binaries) that are external to this repo. 

### CGGTTS for Clock Comparison 🕐 

The [CGGTTS tools](https://github.com/gwbres/cggtts) are developed and maintained by Guillaume W. Bres and hosted on Github.  
Some of the following tutorials require the `cggtts-cli` application to be accessible within the `$PATH`: follow the previous process and apply it to that repository. 
