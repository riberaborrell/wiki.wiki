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

## Update vim
```
brew upgrade vim
```