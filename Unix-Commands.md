# Users and groups
```
# all information about users
getent passwd

# list all users
getent passwd | cut -d':' -f1

# list all sudo users
getent group sudo | cut -d: -f4

# create new group 
groupadd group_name

# add user to a group
useradd -G group_name user_name

# add user to sudoers
adduser user_name sudo
```

# Environment variables
```
# list environment variables
$ printenv

# show your path environment variable
$ echo $PATH

# show your path (human readable)
$ echo "$PATH" | tr ':' '\n'

# remove a directory from path (for example the directories containing anaconda)
$ export PATH=`echo $PATH | tr ":" "\n" | grep -v "anaconda" | tr "\n" ":"`

# check which shell is running
$ echo $0 or echo $SHELL

# set your path
$ export PATH="$PATH:/place/with/the/file"


```

# Storage and Quota
```
# show total storage of a directory
du -h -s -x .

# show recursively the storage of all files/directories of a directory
du -h .

# show recursively the storage of the files/directories of a directory (first level)
du -h --max-depth=1 .

# show the n largest file/directories of a directory
du -a . | sort -n -r | head -n 10
du -a --max-depth=1 . | sort -n -r | head -n 10 
```

```
# show quota
quota -s
```

# find
* find files in a directory: 
```
find /path/to/dir -iname 'regex'
```

* find and delete files in a directory: 
```
find /path/to/dir -name 'file_name' -exec rm {} \;
```

* delete empty directories
```
find /path/to/dir -empty -type d -delete
```


# Rsync and scp
```
# From remote to local
rsync -e ssh user@host:source_directory destination

# From local to remote
rsync -e ssh source_directory user@host:destination

# if we have ssh access
# From remote to local
scp user@host:/path/file /localpath/file
scp -r user@host:/path/folder /localpath/folder
```

# Monitoring process

### ps aux
* list processes
```
# lists processes started by the user who ran the command
$ ps

# lists processes from all users
$ ps -e

# full mode
$ ps -f

# list processes owned by a user
$ ps -u user_name

# list process by id
$ ps -p PID

# where
UID: user ID of the owner of this process
PID: process ID number of the process
PPID: parent process ID of the process
C: pumber of children the process has
STIME: start time
TTY: name of the console that the user is logged in at.
TIME: amount of CPU processing time that the process has used.
CMD: name of the command that launched the process
```
* extended columns
```
# show all columns
$ ps aux

where
USER: user owning the process
PID: process ID of the process
%CPU: It is the CPU time used divided by the time the process has been running.
%MEM: ratio of the process’s resident set size to the physical memory on the machine
VSZ: virtual memory usage of entire process (in KiB)
RSS: resident set size, the non-swapped physical memory that a task has used (in KiB)
TTY: controlling tty (terminal)
STAT: multi-character process state
START: starting time or date of the process
TIME: cumulative CPU time
COMMAND: command with all its arguments
```

### htop
```
$ htop
```



# Others
Remove daemons and agents from startup process
```
/Library/StartUpItems
/Library/LaunchDaemons
/Library/LaunchAgents
```
