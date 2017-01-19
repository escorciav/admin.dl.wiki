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

# Warning

The local storage of each node is striped. It means, **one drive fails and we lose all the data**.

- Local storage is available to avoid reading from storage in other machines.

- Do **not** rely on local storage for saving valuable information