### Virtual evironments
creation / activation / deactivation virtualenv

    virtualenv test-env
    source test-env/bin/activate
    deactivate



see all environment variables

    printenv

print environment variable

    echo $PATH

###  Bash Prompt (Mac)
Customize the bash prompt

    cd ~
    vim .bash_profile
    export PS1=" "

To show the current virtualenv on the bash prompt

    vim .bash_profile
    # Get Virtual Env
    BLUE='\[\033[34m\]'
    if [[ $VIRTUAL_ENV != "" ]]
        then
          # Strip out the path and just leave the env name
          venv=" ${BLUE}(${VIRTUAL_ENV##*/})"
    else
          # In case you don't have one activated
          venv=''
    fi

    #customize setup prompt
    export PS1="${VENV}\D{} \u \W $ "

###  Python (Mac)

https://docs.python.org/3.4/using/mac.html

  4 # Setting PATH for Python 2.7
  5 # The original version is saved in .bash_profile.pysave
  6 PATH="/Library/Frameworks/Python.framework/Versions/2.7/bin:${PATH}"
  7 export PATH
  8 
  9 # Setting PATH for Python 3.4
 10 # The orginal version is saved in .bash_profile.pysave
 11 PATH="/Library/Frameworks/Python.framework/Versions/3.4/bin:${PATH}";
 12 #PATH="/Library/Frameworks/Python.framework/Versions/3.6/bin:${PATH}";
 13 export PATH
 14 
 15 alias python='python3'
 16 alias python2='python2'
 17 alias pip=pip3
 18 alias pip2=pip2



Remove daemons and agents from startup process

    /Library/StartUpItems
    /Library/LaunchDaemons
    /Library/LaunchAgents


###  Shells (Mac)
Bash

.bashrc #new interactive shell (ask for log in)

.bash_profile #after being log in

However, when Terminal.app on MacOS opens a new window, it will run .bash_profile. Not, as users familiar with other Unix systems would expect, .bashrc. Therefore, we could keeep it empty.

bin/bash
bin/zsh --login
