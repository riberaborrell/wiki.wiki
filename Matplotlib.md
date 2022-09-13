## change matplotlib backend


* locate your matplotlib/ configuration directory
```
>>> import matplotlib as mpl
>>> mpl.get_configdir()
```

* display where the currently active matplotlibrc file was loaded from:
```
>>> mpl.matplotlib_fname()
```

* get current backend
```
>>> mpl.get_backend()
```

* change backen configuration in the matplotlibrc file
```
#backend : MacOSX
#backend : agg
backend : qtagg
#backend : tkagg
```

## Matplotlib backend relevant methods
* switch_backend() (https://github.com/matplotlib/matplotlib/blob/main/lib/matplotlib/pyplot.py)
* _get_running_interactive_framework() (https://github.com/matplotlib/matplotlib/blob/main/lib/matplotlib/cbook/__init__.py)

## Matplotlib configuration file
https://matplotlib.org/stable/tutorials/introductory/customizing.html#the-default-matplotlibrc-file


## PyQt5
* tutorial: https://python-qt-tutorial.readthedocs.io/en/latest/
* install
```
# by pip
pip install pyqt5, qtpy

# by conda
conda install pyqt qtpy

```