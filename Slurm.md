# Documentation
https://slurm.schedmd.com/quickstart.html

# User commands
### Partitions
```
# list partitions
$ sinfo

# show partition information
$ scontrol show partition
$ scontrol show partition partition_name

# see memory resources in a partition
$ srun --pty -p partition_name -w node_name bash
$ htop
```


### Nodes
```
# list nodes
$ sinfo -N

# show node information
$ scontrol show node
$ scontrol show node node_name

# show nodes's memory 
$ scontrol -o show nodes | awk '{ print $1, $20}'
```

### Jobs
* reports the state of jobs or job steps
```
$ squeue
$ squeue --me
$ scontrol show job
```

* srun: submits a job for execution or initiates job steps in real time
```
$ srun -p partition_name -w node_name job_command
```

* cancels a job
```
$ scancel job_id
```

* interactive job
```
$ srun --pty --x11 bash
$ salloc --nodes=1 --ntasks-per-node=20 --mem-per-cpu=8G --time=01:00:00 --x11
```

### Logging

```
# display job logging info
$ sacct -j job_id --format="CPUTime, MaxRSS" --units G

# show your sent jobs up to a certain time
$ sacct --starttime YYYY-MM-DD --format=jobid,jobname -u username
```
