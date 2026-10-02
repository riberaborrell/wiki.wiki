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

3. install _tmux plugin manager_ `tpm` (need tmux 1.9!): https://github.com/tmux-plugins/tpm
 
4. install tmux `resurrect` plugin: https://github.com/tmux-plugins/tmux-resurrect


### Settings
Add the following configuration settings in the `~/.tmux.conf` file

Change default prefix, e.g. `C-b` to `C-a`
```
# remap prefix from 'C-b' to 'C-a'
set -g prefix C-a
unbind C-b
bind C-a send-prefix
```

Change default split commands, e.g. we split panes using `|` (vertical split) and `-` horizontal split
```
# split panes using | and -
bind | split-window -h
bind - split-window -v
unbind '"'
unbind %
```

Change default pane switching commands
```
# switch panes using Alt-[ijkl] without prefix
bind -n M-j select-pane -L
bind -n M-l select-pane -R
bind -n M-i select-pane -U
bind -n M-k select-pane -D
```

Change kill command to `k`
```
# change kill command to k
unbind &
bind k kill-pane
```

Enable mouse mode
```
# Enable mouse mode
set -g mouse on
```

Change how to count windows, starting from 1 instead of 0
```
# Start windows and panes at 1, not 0
set -g base-index 1
setw -g pane-base-index 1
```

Reload `~/.tmux.conf` file in shell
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

prefix + Ctrl-s    # save session (resurrect plugin must be installed)
prefix + Ctrl-r    # restore session (resurrect plugin must be installed)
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