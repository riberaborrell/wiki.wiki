The shell is defined as a command line interpreter. The shell provides the user an interface to the UNIX system. It gathers input and executes programs based on that input. 
## Bash Shell

### Login Bash Shell
First process that executes under your userID when you log in for an interactive session. Login shells typically read a file that does things like setting environment variables:
```
/etc/profile (Bourne shell)
~/.profile (Bourne shell)
.bash_profile (Bash)
/etc/zprofile (Zsh)
~/.zprofile (Zsh)
```
The user can add shell customizations:
```
$TERM (type of terminal that we are using)
$PATH (list directories to local commands)
$PS1, $PS2, ... (Bash prompt variables)
```

### Interactive Bash Shell
When you start a shell in a terminal in an existing session, you get an interactive, non-login shell. That shell might read a shell configuration file
```
~/.bashrc (Bash,  invoked as bash
/etc/zshrc (Zsh)
~/.zshrc (Zsh)
```

However, when Terminal.app on MacOS opens a new window, it will run .bash_profile. Not, as users familiar with other Unix systems would expect, .bashrc. Therefore, we could keeep it empty.

### Useful commands
```
# get user
whoami

# get bash history
history

# delete bash history
rm ~/.bash_history or
rm ~/.zsh_history

# reload bashrc settings
source ~/.bashrc
```

## Zsh Shell
### Requisits

Home brew installed


### Zsh Set up
1. Install Zsh shell:

       $ zsh --version # (>=5.0.0 needed)
       $ brew install zsh (OS X)
    
2. Create Zsh rcfile and set shell variable:
     
       vim ~/.zshrc
       SHELL=/bin/zsh

3. Set Zsh shell as a default shell for new windows: 

       change the path order from '/bin/bash' to '/bin/zsh --login' in the Terminal settings.
       
4. Change to Zsh shell:

       exec zsh

5. See the current Shell. (Actually, see the envvariable $SHELL set on the rcfile of the shell)
    
       echo $SHELL


### antigen set up
1. Antigen installation

       $ curl -L git.io/antigen > antigen.zsh

2. Create antigen configuration rc file

       $ vim ~/.antigenrc


3. Load antigen zsh file and settings from the zshrc file

       # open .zshrc file
       $ vim ~/.zshrc

       # add the following lines

       # load antigen
       source "/path-to-your/antigen.zsh"

       # load antigen configurations
       antigen init ~/.antigenrc



Documentaion: https://github.com/zsh-users/antigen


### oh-my-zsh set up

1. Basic installation
       
       sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

