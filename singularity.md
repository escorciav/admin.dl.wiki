# Singularity at Ibex

Date: 31th Jan 2019

The following guide details how to launch a container in Ibex using singularity. The example uses a public image from DockerHub that requires nvidia-driver.

In case of troubles, contact: @Amr (Ibex Application Support) at Ibex-slack.

1. Login to dragon cluster

    `ssh [user-name]@glogin.dragon.kaust.edu.sa`
    
    > Replace [user-name] with your username.
    
2. Load singularity

    `module load singularity/3.0`
    
3. [Build an singularity image](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html?highlight=exec#interact-with-images)

    `singularity build cuda docker://nvidia/cuda:latest`
    
    > Here we use the latest image of cuda from nvidia at DockerHub. [nvidia/cuda:latest] points to the name in DockerHub. `cuda` will be the name of the singularity image.
    
    If the previous command fail try:
    
    `singularity pull docker://nvidia/cuda:latest`
    
4. Move/Copy the image `cuda` to /scratch/dragon/intel/[user-name]/

    `cp cuda /scratch/dragon/intel/$USER/`
    
5. Request an interactive session

    `srun --gres=gpu:1 --time=1:00:00 --partition=debug --pty bash -l`
    
    > That's only for 1 hour, 1 GPU and debug mode i.e. testing code
    
6. Launch the image

    [Let's execute commands in the container](https://www.sylabs.io/guides/3.0/user-guide/quick_start.html?highlight=exec#executing-commands)

    ```bash
    module load singularity/3.0
    singularity shell --nv /scratch/dragon/intel/[user-name]/[image-name]
    ```
    
    > The `--nv` is only required when you plan to use the GPU
    
    If everything works, you should get a functional container. Try the following commands:
    
    ```bash
    nvidia-smi
    nvcc --version
    which nvcc
    ```
    
    You might see something similar to this:
    
    ```
    Singularity cuda:~> nvidia-nvidia-smi
    bash: nvidia-nvidia-smi: command not found
    Singularity cuda:~>     nvcc --version
    nvcc: NVIDIA (R) Cuda compiler driver
    Copyright (c) 2005-2018 NVIDIA Corporation
    Built on Sat_Aug_25_21:08:01_CDT_2018
    Cuda compilation tools, release 10.0, V10.0.130
    Singularity cuda:~>     which nvcc
    /usr/local/cuda/bin/nvcc
    ```