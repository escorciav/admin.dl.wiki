# SLURM

## Interactive sessions

Interactive sessions are available. You should use it to test your code in the cluster before launching several jobs. It's as simple as:

```bash
srun --gres=gpu:titanx:1 --time=1:00:00 --pty bash -l
```

The previous command requests 1 TitanX GPU (`--gres=gpu:titanx:1`) for 1 hour (`--time=1:00:00`) and launch a bash session.

## GPU device ID

You can get the devices ID for the GPUs assigned by SLURM using the environment variable `CUDA_VISIBLE_DEVICES`.

# Useful URLs

[Resource scheduling in SLURM](http://slurm.schedmd.com/gres.html)