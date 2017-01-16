Welcome to the admin.dl wiki!

You will find general guidelines and common use cases of the ivul-gpu mini cluster here.

# Content

1. [Quickstart](#quickstart)

1. [Access](#access)

1. [Workflow](#workflow)

1. [Storage]()

# Quickstart

1. Join our [slack](https://cbrc-kaust.slack.com) room (vcc). Courtesy of the CBRC-hackers at KAUST.

2. Do yourself a favor and get familiar with [modules](http://modules.sourceforge.net/). In most of the cases, people just use it. As a courtesy of CBRC-IT, we have many scripts that simplify the use of programs like Anaconda, MatLab, Caffe, etc.

3. Get familiar with [SLURM](http://slurm.schedmd.com/quickstart.html). Check the examples [here](https://rcweb.kaust.edu.sa/doku.php?id=usersguide:intro_slurm_gpu) and [here](https://rcweb.kaust.edu.sa/doku.php?id=usersguide:intro_slurm), after that write your scripts.

4. Launch your jobs.

# Access

> How can I use the cluster?

```bash
$ssh kw14981.cbrc.kaust.edu.sa
```

If that doesn't work, talk to us in slack.

# Workflow

a personal advice for developing a cool (research) project involving the use of a cluster of computers. Research is between parentheses because this recipe may work with few modifications for other projects.

1. Develop your cool (research) idea.

  This step does not require to work in the cluster. I usually do it in my workstation to respect other users of the cluster. Once you finish developing and **testing** your app, you are ready for the next step.

  TLDR: Note that *test* is in bold, the reason is simple if your app runs with errors or raise exceptions that you don't expect, you will start blaming the cluster or in the worst case, you will get lost in the middle of multiple nodes XD.

2. Ensure that your data is accessible

  Most of the time, we are working on datasets, loading text files, etc. Make sure that the data is in the cluster in the best location.

  TLDR: Do this with `scp` or `rsync`. Be aware that each cluster is unique, so it's possible that you need to move data internally to get the best of the computational resources.

3. Double check software requirements of your work

  If you are a good developer, you know the requirements of your app. If not, start using something that looks like a package manager for your app to handle this step.

  TLDR: Using platforms like *MatLab* or *Anaconda* help you to keep track the software stack of your app. For Python, *pip* and *virtualenv* are also useful tools to ease the hassle of tracking and installing requirements.

4. Ensure that all your requirements are in the cluster

  Hopefully, the team behind you already installed multiple of the requirements that you need. If not, install them.

  TLDR: when your team has not installed the software that you needs, it's when tools like *Anaconda*, *pip*, and *virtualenv* shine more. These can help you to install packages as long as someone else (in the world) writes how to install them.  
For security and maintainability, you won't be *sudo* user so forget about installing with `sudo apt-get install` or a variant of it. Your alternatives are (a) Compile all your dependencies, (b) Copy binaries compiled for the OS and architecture of your cluster, and (c) Request them to the cluster admin. Keep in mind that the time to get your dependencies from the admin will be directly proportional to the number of requests divided by the number of cluster maintainers and a function of the experience of admin  😆 😆 😆 .

5. Install your code

  Once you are ready, go ahead *compile* and **run a simple test** of your code. Preferably, launch an interactive session so you can control every step of the process. If you are a pro, you already have a bunch of test routines so launch a job that executes them :wink:.

6. Write your slurm scripts

  At this point, you are one step before your final goal. Just write a text file with SLURM specs to execute your jobs. If they are many, it may be useful to write a wrapper that generates the text files.

7. Launch your jobs

  `sbatch` is your friend.

8. Collect your results

  I would like to help you but it's user and task dependent. It's here to help you keep it in your mind.

9. Analyze your results.

  Are they good enough? (Habemus paper?)

  If yes, abort.

  If not, go back to 1. Upps, I didn't mention that it's a cycle 😄 