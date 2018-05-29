## Bash Shell

.bashrc #new interactive shell (ask for log in)

.bash_profile #after being log in

However, when Terminal.app on MacOS opens a new window, it will run .bash_profile. Not, as users familiar with other Unix systems would expect, .bashrc. Therefore, we could keeep it empty.

## Zsh Shell
### Requisits

Home brew installed


### Zsh Set up
1. Install Zsh shell:

       zsh --version # (>=5.0.0 needed)
       brew install zsh 
    
2. Create Zsh rcfile and set shell variable:
     
       vim ~/.zshrc
       SHELL=/bin/zsh

3. Set Zsh shell as a default shell for new windows: 

       change the path order from '/bin/bash' to '/bin/zsh --login' in the Terminal settings.
       
4. Change to Zsh shell:

       exec zsh

5. See the current Shell. (Actually, see the envvariable $SHELL set on the rcfile of the shell)
    
       echo $SHELL 

### oh-my-zsh set up

1. Basic installation
       
       sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"

2. Antigen installation

       curl -L git.io/antigen > antigen.zsh

### personal ~/.zshrc file


```
# Setting PATH for Python 2.7
# The original version is saved in .bash_profile.pysave
PATH="/Library/Frameworks/Python.framework/Versions/2.7/bin:${PATH}"
export PATH

# Setting PATH for Python 3.4
# The orginal version is saved in .bash_profile.pysave
PATH="/Library/Frameworks/Python.framework/Versions/3.4/bin:${PATH}";
#PATH="/Library/Frameworks/Python.framework/Versions/3.6/bin:${PATH}";
export PATH

# postgresql configuration in .zshrc
# Setting PATH for posgreSQL 9.3
#PATH="/Library/PostgreSQL/9.3/bin:$PATH";
PATH="/Library/PostgreSQL/9.5/bin:$PATH";
export PATH

# alias
alias python='python3'
alias python2='python2'
alias pip=pip3
alias pip2=pip2
```