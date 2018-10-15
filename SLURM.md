# Interactive sessions

Interactive sessions are available. You should use it to test your code in the cluster before launching several jobs. It's as simple as:

```bash
srun --gres=gpu:titanx:1 --time=1:00:00 --pty bash -l
```

The previous command requests 1 TitanX GPU (`--gres=gpu:titanx:1`) for 1 hour (`--time=1:00:00`) and launch a bash session.

# GPU device ID

It seems that SLURM takes care of setting `CUDA_VISIBLE_DEVICES` properly for you, thus you don't have to worry about that. AFAIK, it uses 0 indexed notation. If you request 1 GPU, your device will be the number `0`. You got the pattern, right? if not feel free to ask :wink: .

I tested this in the past. The conclusion was to **not** use the content of `CUDA_VISIBLE_DEVICES` in your program. Why? check [this example](https://github.com/escorciav/admin.dl/tree/master/slurm/set_device) and the conclusions.

You can read more about it, [here](http://slurm.schedmd.com/gres.html)

# Jobs arrays

Allow to submit a collection of similar jobs. You should use the argument `--array` in order to make use of this feat.

Be aware of these environment variables to modularize your script `SLURM_JOB_ID`, `SLURM_ARRAY_JOB_ID `, `SLURM_ARRAY_TASK_ID `.

You can read more about it [here](http://slurm.schedmd.com/job_array.html)

# Multi-core jobs

Multi-threading is a little bit *confusing* in SLURM. Indeed, it is confusing even without it (Is it multi-core or multi-threading?) :laughing:.

You must enable the flags `-n / --ntasks` and `--ntasks-per-core` before observing multi-core parallelism.

You can read more about it [here](https://slurm.schedmd.com/cpu_management.html).

> Notes
>- I consider it confusing because SLURM defines its own terminology. However, it is very consistent and reliable once you figure it out.
> - Not assume anything mentioned here as granted. Try yourself and check

# List detailed information of job

Run it for troubleshooting or if you delete your scripts :wink:

`scontrol show jobid -dd [jobid]`

# Control the execution of your jobs

## Cancel jobs

`scancel [jobid(s)]`

The (s) means that you can pass multiple e.g. 1_[3-4] will cancel task 3-4 of job-id 1.

## Hold

`scontrol hold [jobid(s)]`

Example:

`scontrol hold 57829_11-80`

in that case the elements `11-80` from the job-array `57829` are held.

Useful cases:
- edit your config files or code while job was already dispatched.
- be a nice friend, share cluster with others.

## Release

Useful after you held your jobs.

`scontrol release [jobid(s)]`

## Update array throttle

You can limit and update the number of jobs running concurrently with the following command:

`scontrol update ArrayTaskThrottle=12 JobId=57829`

That will limit the number of concurrent items in the array of the job id `57829` to `12`.

That's useful when no one was using the cluster, but suddenly in the afternoon few people need resources but you are consuming them :wink: 

[Credits](https://help.rc.ufl.edu/doc/SLURM_Job_Arrays#Using_scontrol_to_modify_throttling_of_running_array_jobs)

## Module
Commonly used module commands.

- module - shows the list of module commands
- module purge - unload all modules
- module avail - shows a list of "available" modules
- module list - shows a list of loaded modules
- module load <name> - loads a module
## TODO

Commonly used slurm variables in dragon
Commonly used slurm variables in skynet

# Useful URLs

There must be moany websites about this but [**this**](https://rc.fas.harvard.edu/resources/documentation/convenient-slurm-commands/) is really handy. I index some commands from there here :smile:  