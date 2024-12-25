# Getting started

Prior diving into our [Tutorials serie](https://github.com/georust/rinex/tree/main/tutorials),
you need the toolbox at your disposal. The tutorials serie is simply a superset of scripts
that you can either run or emulate on your side. 

## Environment

Our tutorials need you to define where the tools have been installed. 
This make the example scripts compatible with [downloaded binaries](#download-binaries), 
instead of [manually built](#build-from-sources-).

Prior getting started, you need to define the `$GEORUST_TOOLBOX` variable. We illustrate
that in the two following paragraphs.

One last variable that our toolbox may use and is convenient for you, is the `$GEORUST_WORKSPACE`
variable. We illustrate that one when we actually deploy the applications.

## Download the toolbox

The easiest option to get started, is to download the latest tools [from the release Portal](https://github.com/georust/rinex/releases). Each release of this ecosystem publishes the released binaries, 
so you don't have to build them yourselves, we did it for you thanks to `Docker`. 

Let's say you work on Linux 64bit, you should download the `x86_x64-unknown-linux` toolbox.   
In the following example, I'll install the current version to `/opt/georust` which then becomes my
toolset:

```bash
mkdir -p /opt/georust
tar -xf ~/Downloads/rinex-0.17.0-alpha-1-x86_64-unknown-linux-gnu.tar.gz /opt/georust
export PATH=${PATH}:/opt/georust/rinex-0.17.0-alpha-1-x86_64-unknown-linux-gnu
```

Now verify your setup with:

```bash
rinex-cli --version
```

You can then conveniently install several versions of the toolbox, and simply manage which version
to use, with your `$PATH` variable.

## Build from sources 🔨

Because the serie spans all suported applications, it recommends you build all the tools
with all features activated. This is kind of a heavy process. If you know what you're doing,
to can remain focused on the topics you are interested. It is simpler for us to require so,
and garantee that all scripts may run correctly.

As a side note, we recommend using the [rustup](https://rustup.rs/) toolchain manager, which is Linux and Win64 compatible.
It is very similiar to a Python environment manager. It is to this day, the easiest option to install the Rust compiler
and manage its version.

It may be useful to start by updating your environment, `rustup` make that process fairly easy:

```bash
rustup update
```

Obtain the sources from our `git` repo:

```bash
git clone https://github.com/georust/rinex
```

Build the toolbox with all features activated:

```
cargo build --all-features -r
```

It is important to build your binaries with the `--release,-r` flag, it will makes
the sessions _much much_ more efficient. Now, simply add the released tools to your path, with:


```bash
export PATH=${PATH}:/target/release
```

Verify your setup with:

```bash
rinex-cli --version
```

## Define your workspace

All the `georust` applications use the `$GEORUST_WORKSPACE` variable, that allows
you to conveniently manage where we will generate output products. It obviously
needs write access to that location.

If you don't want to work with that variable, you can use `--workpace,-w` in all session
to specify a custom location. 

If you don't specify that variable, the applications will create a local `WORKSPACE` directory,
which means you need write access to where you summon the toolbox.

As an example on Linux:

```bash
export GEORUST_WORKSPACE=/tmp/WORKSPACE
```

Loading Data into RINEx-Cli 
===========================

Before concluding this page and 
moving on to the [Tutorials serie](https://github.com/georust/rinex/tree/main/tutorials), 
it is utterly important that we explain how to load data into the toolbox.
For one reason that its behavior is highly dependent on the data that has been loaded 
(also referred to as _Input Products_). The tutorials also expect you to understand the following chapter.

Most tools expect at least one input file.

## Command line interface

Our command line applications all share the same options to load input products:

- `--fp,-f`: to load a single file.
- `--dir,-d`: to recursively load a directory, for applications like `rinex-cli` that
may work on supersets of file. 

In the case of applications that accept `--dir,-d`, we'll use a default recursive depth
of 5, and you may use `--depth` to increate that depth, if this is not enough.

The default depth of 5 is compatible with most folder architecture, for example:

```bash
/DATA
  /2023/
    /364
       /RINEX
       /SP3
    /365
       /RINEX
       /SP3
  /2024/
    /001
       /RINEX
       /SP3
    /002
       /RINEX
       /SP3
```

`-d` in `rinex-cli` allows you to load

- Year 2023 entirely
- RINEx and/or SP3 product from 2023
- Years 2023+2024 entirely


Here are a few command line examples where we load data into `rinex-cli`:

1. Loading a single file

```bash 
rinex-cli \
  --fp test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz 
```

2. Post processed navigation requires a minimum of two files

```bash 
rinex-cli \
  --fp test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
```

3. Complete PPP setup:

```bash 
rinex-cli \
  --fp test_resources/CRNX/V3/ESBC00DNK_R_20201770000_01D_30S_MO.crx.gz \
    --fp test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    --fp test_resources/NAV/V3/ESBC00DNK_R_20201770000_01D_MN.rnx.gz \
    --fp test_resources/SP3/GRG0MGXFIN_20201770000_01D_15M_ORB.SP3.gz
```


## File compression

All our tools support CRINEx (Compact RINEx) natively.  
All our tools accept Gzip compressed files but they need to be named `.gz` so we understand the format.   
`Z` compression is currently not supported, so you have to manually decompres them first prior injecting
into the toolbox.

## What's next

Now move on to the [Tutorials serie](https://github.com/georust/rinex/tree/main/tutorials). 
They will try to illustrate each options of the toolbox. The range of applications vary a lot,
most applications will require to load at least one file to actually do something, as explained here.
Yet, the rest of the command line highly depends on the context.