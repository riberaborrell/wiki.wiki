Documentation:
```
source: https://www.python.org
```

## Installation with Brew:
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

## Install multiple versions of python
#### Keeping multiple versions on brew
Find the Formula for the python version that you need
https://github.com/Homebrew/homebrew-core/blob/master/Formula/python.rb

```
$ brew unlink python
$ brew install --ignore-dependencies https://raw.githubusercontent.com/Homebrew/homebrewcore/f2a764ef944b1080be64bd88dca9a1d80130c558/Formula/python.rb

# list installed python versions
$ ls /usr/local/Cellar/python

# switch between installed python versions
brew switch python version
```

#### Using Pyenv
```
brew update
brew install pyenv
echo 'eval "$(pyenv init -)"' >> ~/.bash_profile
source ~/.bash_profile
pyenv install 3.5.0
pyenv install 3.7.0
pyenv install -l | grep -ow [0-9].[0-9].[0-9]
pyenv versions
pyenv local 3.x.x
pyenv global 3.x.x
```
Error: can't decompress data; zlib not available
```
brew install readline xz
xcode-select --install
brew install zlib
```