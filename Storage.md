Upon completely configuring storage, it should (hopefully) look like this:

On each node & master:

```
/local/scratch
/local/zscratch (compressed area)
/bscratch/skynet
/home
/cbrc/[software|modules|slurm]
```

For `/local/scratch`, each nodes local version will be available on any node at `/nscratch/NODENAME`. That is, you can reach any nodes local scratch from any other node or the master.