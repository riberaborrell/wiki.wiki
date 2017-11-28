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
