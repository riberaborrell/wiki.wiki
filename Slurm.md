## Documentation
https://slurm.schedmd.com/quickstart.html

## User commands
* reports the state of partitions and nodes managed by Slurm
```
$ sinfo
$ scontrol show partition
```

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

* see memory resources in a partition
```
$ srun --pty -p partition_name -w node_name bash
$ htop
```

* display job logging info
```
$ sacct -j job_id --format="CPUTime, MaxRSS" --units G
```
