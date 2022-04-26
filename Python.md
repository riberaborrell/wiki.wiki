# Uninstall Python (OS X)

### Uninstall MacPorts
```
https://guide.macports.org/chunked/installing.macports.uninstalling.html
```

### Uninstall previous python versions
* Determine python location
```
$ which python
```
* list installed python versions
```
$ ls /usr/local/Cellar/python
```
* uninstall python (Homebrew)
```
$ brew uninstall --ignore-dependencies python
```

# Install Python (OS X)
### Install Python with Pyenv
* Install pyenv
```
$ brew update
$ brew install pyenv
```
* check all versions available and install version
```
$ pyenv install -l
$ pyenv install 3.9.7
```
* list of all Python versions installed
```
$ pyenv versions
```
* Setting local and global version
```
$ pyenv local 3.8.2
$ pyenv global 3.8.2
```
* find directory of a particular python version
```
$ pyenv prefix 3.9.7
```

# Package installer for Python (PIP)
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

# Virtual Environments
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

# Issues

## OS X 10.13.6
see: https://stackoverflow.com/questions/71728145/problem-with-python-pil-dylib-and-compatibility-with-macos