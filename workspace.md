Define your workspace 📈 
========================

Now that you have our applications at your disposal, you want to define your `Workspace`. 

The Workspace is where all output products are to be genereated.   

All our apps use either 
* the `RINEX_WORKSPACE` environment variable. This one is prefered.
If you're familiar with ENV variables, simply define your workspace this way.
* the `--workspace (-w)` flag to define a workspace location for this session
* If none of those were provided, we will attempt at creating a local `WORKSPACE` folder.

## What's next

- [Perform file operations](./FOPS)
- [Plot your dataset](./Graph-mode)
- [Perform QC analysis](./Quality-Check)
- [Resolve PVT solutions](./Positioning)
- [Resolve CGGTTS solutions](./CGGTTS)
