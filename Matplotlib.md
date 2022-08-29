## change matplotlib backend


```
# locate your matplotlib/ configuration directory
>>> import matplotlib as mpl
>>> mpl.get_configdir()

# display where the currently active matplotlibrc file was loaded from:
>>> import matplotlib as mpl
>>> mpl.matplotlib_fname()

# get current backend
>>> import matplotlib
>>> matplotlib.get_backend()
```

maplotlibrc file template: https://matplotlib.org/stable/tutorials/introductory/customizing.html#the-default-matplotlibrc-file


## Errors

* ImportError: Failed to import any qt binding
```
pip install PyQt5
```