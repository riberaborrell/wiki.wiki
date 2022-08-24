# Usage


```
# locate your matplotlib/ configuration directory
>>> import matplotlib as mpl
>>> mpl.get_configdir()

# get current backend
>>> import matplotlib
>>> matplotlib.get_backend()
```


## Errors

* ImportError: Failed to import any qt binding
```
pip install PyQt5
```