# Tmux

### Documentation
https://github.com/tmux/tmux/wiki

### Installation

1. add .tmux.conf file

2. install tmux plugin manager (need tmux 1.9!): https://github.com/tmux-plugins/tpm
 
3. install tmux resurrect plugin: https://github.com/tmux-plugins/tmux-resurrect

### Usefull commands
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

# reload tmux config within tmux
ctrl-b + :
:source-file ~/.tmux.conf

# reload tmux config in shell
$ tmux source-file ~/.tmux.conf
```

# Screen

### Usefull commands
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