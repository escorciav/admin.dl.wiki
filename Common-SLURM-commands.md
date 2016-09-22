# SLURM

## Interactive sessions

Interactive sessions are available. You should use it to test your code in the cluster before launching several jobs. It's as simple as:

```bash
srun --gres=gpu:titanx:1 --time=1:00:00 --pty bash -l
```

The previous command requests 1 TitanX GPU (`--gres=gpu:titanx:1`) for 1 hour (`--time=1:00:00`) and launch a bash session.

## GPU device ID

You can get the devices ID for the GPUs assigned by SLURM using the environment variable `CUDA_VISIBLE_DEVICES`.

It seems that you should not use the content of `CUDA_VISIBLE_DEVICES` in your program. Why? check [this example](https://github.com/escorciav/admin.dl/tree/master/slurm/set_device) and the conclusions :wink:

## Jobs arrays

Allow to submit a collection of similar jobs. You should use the argument `--array` in order to make use of this feat.

Be aware of these environment variables to modularize your script `SLURM_JOB_ID`, `SLURM_ARRAY_JOB_ID `, `SLURM_ARRAY_TASK_ID `.

## Conda environment activation

It seems that launching multiple `conda` instances may [yield to errors](https://github.com/conda/conda/issues/356). I have overcome this kind of error either by one of the two options:

1. Setting up the environment variables (conda, PYTHONPATH, module, etc.) before launching the jobs.

2. Safety bash sourcing the activation of the environment.

```bash
while true; do
  source my_awesome_script_setting_env_vars_XD.sh
  if [ $? -eq 0 ]; then
    break;
  else
     sleep $[ ( $RANDOM % 10 ) + 1 ]s
  fi
done
```

# Useful URLs

[Resource scheduling in SLURM](http://slurm.schedmd.com/gres.html)

[Job arrays](http://slurm.schedmd.com/job_array.html)