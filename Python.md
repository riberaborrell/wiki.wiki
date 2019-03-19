Documentation:
```
source: https://www.python.org
```

Installation:
```
$ brew install python
```

Errors:
```
$ brew link python
$ Error :...
  'Permission denied @ dir_s_mkdir - /usr/local/Frameworks

# Create the missing directory:
$ sudo mkdir /usr/local/Frameworks
# Permission the directory correctly:
$ sudo chown $(whoami):admin /usr/local/Frameworks
```