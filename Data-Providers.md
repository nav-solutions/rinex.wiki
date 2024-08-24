Tutorial series
===============

The tutorials are hosted within the [RINEX repo](https://github.com/georust/rinex/tutorials) and
all rely on data hosted within the repo directly, which makes them self sustainable and you can reproduce 
all of them locally.

In that sense, our RINEX repo serves as a complete set of example, almost teaching ecosystem, spanning all applications.  
Whether the examples already exist or not is only tied to our schedule and work capacity (any contribution is valued).

You can then replace our examples with your own data and get started quickly.

# Data Sources

If you're not part of an organization that produces RINEX itself, and want to use custom data, you will need to retrieve it somehow.  
One option is the [US Earth Data](https://cddis.nasa.gov/archive/gnss/products/) portal, which is free
but requires to create an account first. 
  
We don't host any solution to download RINEX or GNSS data "easily" at the moment, so you will have to either
use third party tools or do it manually.

## IGS Network Portal

The [IGS World Wide Network](https://network.igs.org/) is a high quality portal to navigate all IGS stations.
You will find information on any GNSS station that publishes their data openly. Most of our example data come from
such stations.

## Next step

- [Learn how to load RINEX files](./File-Loading)
- [Define your workspace](./Workspace)
- [Learn more about the CRINEX compression algorithm](./Crinex)
- [Perform other File Operations](./FOPS)
