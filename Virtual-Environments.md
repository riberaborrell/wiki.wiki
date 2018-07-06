```
# install pip
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py

# update pip 
python ./get-pip.py
pip install --upgrade setuptools

# creation / activation / deactivation virtualenv
python -m venv /path/to/new/virtual/environment
source /path/to/new/virtual/environment/bin/activate
deactivate

# see all environment variables
printenv

# print environment variable
echo $PATH
```