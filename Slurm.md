## Documentation
https://slurm.schedmd.com/quickstart.html

## User commands
* reports the state of partitions and nodes managed by Slurm
```
$ sinfo
```

* reports the state of jobs or job steps
```
$ squeue
$ squeue --me
```

* srun: submits a job for execution or initiates job steps in real time
```
$ srun -p partition_name job_command
```

* cancels a job
```
$ scancel job_id
```

* see memory resources in a partition
```
$ srun --pty -p partition_name bash
$ htop
```