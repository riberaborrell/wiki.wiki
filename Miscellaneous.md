## Unix Commands
Screen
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

## Others
Remove daemons and agents from startup process
```
/Library/StartUpItems
/Library/LaunchDaemons
/Library/LaunchAgents
```
