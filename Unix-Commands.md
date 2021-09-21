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

# Storage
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

# Terminal Multiplexer

## Screen
```
# make new session
screen -S sessionname

# leave session
ctrl-a + d

# list all screens sessions
screen -ls

# reattach a session
screen -r sessionname

# kill screen
screen -S 23536 -X quit
```

## Tmux sessions
```
# make new session
tmux

# rename session
ctrl-b + $

# leave session
ctrl-b + d

# list all sessions
tmux ls

# reattach a session
tmux a -t sessionname

# create a window
ctrl-b + c

# rename a window
ctrl-b + ,

# split horizontally
ctrl-b + "

# split vertically
ctrl-b + %

# close pane or window
ctrl-b + x
```

# Rsync and scp
```
# From remote to local
rsync -e ssh user@host:source_directory destination
# From local to remote
rsync -e ssh source directory user@host:destination

# if we have ssh access
# From remote to local
scp user@host:/path/file /localpath/file
scp -r user@host:/path/folder /localpath/folder
```

# Others
Remove daemons and agents from startup process
```
/Library/StartUpItems
/Library/LaunchDaemons
/Library/LaunchAgents
```
