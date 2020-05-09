# Python in OS X
## Uninstall MacPorts
```
https://guide.macports.org/chunked/installing.macports.uninstalling.html
```

## Uninstall previous python versions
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

## Install Python with Pyenv
* Install pyenv
```
$ brew update
$ brew install pyenv
```
* check all versions available and install version
```
$ pyenv install -l
$ pyenv install 3.8.2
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

## old
$ brew link python
$ Error :...
  'Permission denied @ dir_s_mkdir - /usr/local/Frameworks

# Create the missing directory:
$ sudo mkdir /usr/local/Frameworks
# Permission the directory correctly:
$ sudo chown $(whoami):admin /usr/local/Frameworks

Documentation:
```
source: https://www.python.org
```

```

#### Keep multiple python versions
Find the Formula for the python version that you need
https://github.com/Homebrew/homebrew-core/blob/master/Formula/python.rb

```
$ brew unlink python
$ brew install --ignore-dependencies https://raw.githubusercontent.com/Homebrew/homebrew-core/f2a764ef944b1080be64bd88dca9a1d80130c558/Formula/python.rb

# list installed python versions
$ ls /usr/local/Cellar/python

# switch between installed python versions
brew switch python version
```