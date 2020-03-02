### Users and groups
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

### Storage
```
# show total storage of a directory
du -h -s -x .

# show storage of a directory
du -h .

# show the largest file/directories
du -a . | sort -n -r | head -n 10 
```

### Screen
```
# make new session
screen -S sessionname

# leave session
cntr-a + d

# list all screens sessions
screen -ls

# reattach a session
screen -r sessionname

# kill screen
screen -S 23536 -X quit
```

### Others
Remove daemons and agents from startup process
```
/Library/StartUpItems
/Library/LaunchDaemons
/Library/LaunchAgents
```
