Documentation:
```
source: https://www.python.org
```

## Python Installation with Brew:
```
$ brew update
$ brew install python
```

Error by linking:
```
$ brew link python
$ Error :...
  'Permission denied @ dir_s_mkdir - /usr/local/Frameworks

# Create the missing directory:
$ sudo mkdir /usr/local/Frameworks
# Permission the directory correctly:
$ sudo chown $(whoami):admin /usr/local/Frameworks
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