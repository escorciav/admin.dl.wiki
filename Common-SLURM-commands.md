# SLURM

## Interactive sessions

Interactive sessions are available. You should use it to test your code in the cluster before launching several jobs. It's as simple as:

```bash
srun --gres=gpu:titanx:1 --time=1:00:00 --pty bash -l
```

# Useful URLs

?