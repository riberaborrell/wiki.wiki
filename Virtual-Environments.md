## Package installer for Python (PIP)
1. install pip
```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py
```

2. update pip 
```
python ./get-pip.py
pip install --upgrade setuptools
```

3. uninstall all packages
```
pip uninstall -y -r <(pip freeze)
```

## Virtual Environments
1. creation / activation / deactivation virtualenv
```
python -m venv /path/to/new/virtual/environment
source /path/to/new/virtual/environment/bin/activate
deactivate
```

2. see all environment variables
```
printenv
```

3. print environment variable
```
echo $PATH
```