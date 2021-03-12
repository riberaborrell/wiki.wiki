### Cpu info
- OS X
```
# list all the currently available non-opaque values
$ sysctl -a

# model name
$ sysctl -a | grep machdep.cpu.brand_string

# number of cores
$ sysctl -a | grep machdep.cpu.core_count

# number of threads
$ sysctl -a | grep machdep.cpu.thread_count
```

- Linux
```
# show cpu information file
$ cat /proc/cpuinfo

# model name
$ cat /proc/cpuinfo | grep 'model name' | uniq

# processing units
$ cat /proc/cpuinfo | grep processor | wc -l

```