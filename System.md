# CPU INFO

#### OS X
List all the currently available non-opaque values
```
sysctl -a
```

Print CPU model name
```
sysctl -a | grep machdep.cpu.brand_string
```

Print number of cores
```
sysctl -a | grep machdep.cpu.core_count
```

Print number of threads
```
sysctl -a | grep machdep.cpu.thread_count
```

#### Linux

Show CPU information file
```
cat /proc/cpuinfo
```

Print CPU model name
```
cat /proc/cpuinfo | grep 'model name' | uniq
```

Print processing units
```
cat /proc/cpuinfo | grep processor | wc -l
```

# GPU INFO

#### OS X
Show info related to the graphics and displays
```
system_profiler SPDisplaysDataType
```

Print GPU model name
```
system_profiler SPDisplaysDataType | grep 'Chipset Model'
```

Video RAM
```
system_profiler SPDisplaysDataType | grep VRAM
```

#### Linux
```
lspci | grep VGA
```