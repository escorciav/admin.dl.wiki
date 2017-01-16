# Overcoming Race Conditions

It seems that conda [does not handle race conditions](https://github.com/conda/conda/issues/356) in a systematic way. This can be an issue if you launch several jobs at the same time requesting a conda environment. There are two hacks to get around this issues:

1. Set up the environment variables (conda, PYTHONPATH, module, etc.) before launching the job.

2. A little bit of bash scripting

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