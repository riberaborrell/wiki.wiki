# Tmux

### Documentation
https://github.com/tmux/tmux/wiki

### Installation

1. add .tmux.conf file

2. install tmux plugin manager (need tmux 1.9!): https://github.com/tmux-plugins/tpm
 
3. install tmux resurrect plugin: https://github.com/tmux-plugins/tmux-resurrect

### Useful commands

#### Outside a session
```
# make new session
tmux

# list all sessions
tmux ls

# reattach a session
tmux a -t sessionname

# reload tmux config in shell
$ tmux source-file ~/.tmux.conf
```


#### Inside a session
```
# rename session
prefix + $

# leave session
prefix + d

# create a window
prefix + c

# rename a window
prefix + ,

# split horizontally
prefix + "

# split vertically
prefix + %

# close pane or window
prefix + x

# reload tmux config within tmux
prefix + :
:source-file ~/.tmux.conf
```


# Screen

### Useful commands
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