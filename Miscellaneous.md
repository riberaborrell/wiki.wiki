###  Shells (Mac)
#### Bash Shell

.bashrc #new interactive shell (ask for log in)

.bash_profile #after being log in

However, when Terminal.app on MacOS opens a new window, it will run .bash_profile. Not, as users familiar with other Unix systems would expect, .bashrc. Therefore, we could keeep it empty.


#### zsh Shell
change the path order from '/bin/bash' to '/bin/zsh --login' in the Terminal settings. 

install zsh through homebrew (http://sourabhbajaj.com/mac-setup/iTerm/zsh.html)

python configuration in .zshrc

    # Setting PATH for Python 2.7
    # The original version is saved in .bash_profile.pysave
    PATH="/Library/Frameworks/Python.framework/Versions/2.7/bin:${PATH}"
    export PATH

    # Setting PATH for Python 3.4
    # The orginal version is saved in .bash_profile.pysave
    PATH="/Library/Frameworks/Python.framework/Versions/3.4/bin:${PATH}";
    #PATH="/Library/Frameworks/Python.framework/Versions/3.6/bin:${PATH}";
    export PATH

    alias python='python3'
    alias python2='python2'
    alias pip=pip3
    alias pip2=pip2

postgresql configuration in .zshrc

    # Setting PATH for posgreSQL 9.3
    #PATH="/Library/PostgreSQL/9.3/bin:$PATH";
    PATH="/Library/PostgreSQL/9.5/bin:$PATH";
    export PATH



### Virtual evironments
creation / activation / deactivation virtualenv

    virtualenv test-env
    source test-env/bin/activate
    deactivate



see all environment variables

    printenv

print environment variable

    echo $PATH

Remove daemons and agents from startup process

    /Library/StartUpItems
    /Library/LaunchDaemons
    /Library/LaunchAgents
