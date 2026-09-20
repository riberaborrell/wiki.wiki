# Tmux

### Documentation
https://github.com/tmux/tmux/wiki

### Installation

1. install tmux
```
brew install tmux    # os x
apt install tmux     # debian or ubuntu
```

2. add `~/.tmux.conf` file

3. install tmux plugin manager (need tmux 1.9!): https://github.com/tmux-plugins/tpm
 
4. install tmux resurrect plugin: https://github.com/tmux-plugins/tmux-resurrect


### Settings
Change default prefix, e.g. `C-b` to `C-a` (add lines in the `~/.tmux.conf` file)
```
set -g prefix C-a
unbind C-b
bind C-a send-prefix
```
Reload tmux config in shell
```
tmux source-file ~/.tmux.conf  
```

### Useful commands

#### Outside a session
```
tmux                     # make new session
tmux ls                  # list all sessions
tmux a -t sessionname    # reattach a session
```


#### Inside a session
```
prefix + $    # rename session
prefix + d    # leave session
prefix + c    # create a window
prefix + ,    # rename a window
prefix + "    # split horizontally
prefix + %    # split vertically
prefix + x    # close pane or window
prefix + :    # reload tmux config within tmux
:source-file ~/.tmux.conf
```


# Screen

### Useful commands
```
screen -S sessionname      # make new session
ctrl-a + d                 # leave session
screen -ls                 # list all screens sessions
screen -r sessionname      # reattach a session
screen -S 23536 -X quit    # kill screen
```