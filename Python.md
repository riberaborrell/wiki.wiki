# Python

## Table of Contents
- [[Python Version Management](https://github.com/riberaborrell/wiki/wiki/Python/_edit#python-version-management)](#python-version-management)
- [[Package Management](https://github.com/riberaborrell/wiki/wiki/Python/_edit#package-management)](#package-management)
- [[Virtual Environments](https://github.com/riberaborrell/wiki/wiki/Python/_edit#virtual-environments)](#virtual-environments)
- [[Dependency Management](https://github.com/riberaborrell/wiki/wiki/Python/_edit#dependency-management)](#dependency-management)
- [[Development Tools](https://github.com/riberaborrell/wiki/wiki/Python/_edit#development-tools)](#development-tools)
- [[Useful Commands](https://github.com/riberaborrell/wiki/wiki/Python/_edit#useful-commands)](#useful-commands)
- [[Troubleshooting](https://github.com/riberaborrell/wiki/wiki/Python/_edit#troubleshooting)](#troubleshooting)

---

## Python Version Management

### Install Python with pyenv (Recommended)

pyenv allows you to easily switch between multiple Python versions.

**Install pyenv:**

_mac OS_
```bash
brew update
brew install pyenv
```
_Linux_
```bash
curl https://pyenv.run | bash
```

**Configure shell (add to ~/.zshrc or ~/.bashrc):**
```bash
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

**Basic pyenv commands:**
```bash
# List all available Python versions
pyenv install -l

# Install a specific version
pyenv install 3.13.0
pyenv install 3.12.8

# List installed versions
pyenv versions

# Set global Python version
pyenv global 3.13.0

# Set local Python version (for current directory)
pyenv local 3.12.8

# Set shell Python version (for current shell session)
pyenv shell 3.11.5

# Find installation directory
pyenv prefix 3.13.0

# Uninstall a version
pyenv uninstall 3.11.5
```

### Alternative: Python from Homebrew (macOS)
```bash
# Install latest Python
brew install python

# Install specific version
brew install python@3.12

# Check version
python3 --version
```

---

## Package Management

### pip (Built-in Package Installer)

Modern Python (3.4+) includes pip by default.

**Basic pip commands:**
```bash
# Check pip version
pip --version

# Upgrade pip
python -m pip install --upgrade pip

# Install a package
pip install numpy

# Install specific version
pip install numpy==1.24.0

# Install with version constraints
pip install "numpy>=1.24.0,<2.0.0"

# Upgrade a package
pip install --upgrade numpy

# Uninstall a package
pip uninstall numpy

# List installed packages
pip list

# Show package information
pip show numpy

# Search for packages
pip search matplotlib  # Note: Currently disabled on PyPI

# Install from requirements file
pip install -r requirements.txt

# Install editable/development mode
pip install -e .

# Install from git repository
pip install git+https://github.com/user/repo.git
```

**Generate requirements:**
```bash
# Generate requirements.txt
pip freeze > requirements.txt

# Better: use pip-tools (see below)
```

### uv (Modern, Fast Package Manager)

uv is a modern Python package manager written in Rust - significantly faster than pip.

**Install uv:**
```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or via pip
pip install uv
```

**Basic uv commands:**
```bash
# Create virtual environment
uv venv

# Install packages
uv pip install numpy

# Install from requirements
uv pip install -r requirements.txt

# Sync dependencies (like npm install)
uv pip sync requirements.txt

# Compile requirements
uv pip compile pyproject.toml -o requirements.txt
```

### pip-tools (Dependency Pinning)

**Install:**
```bash
pip install pip-tools
```

**Usage:**
```bash
# Create requirements.in with your direct dependencies
echo "numpy" > requirements.in
echo "pandas" >> requirements.in

# Generate locked requirements.txt
pip-compile requirements.in

# Install from locked requirements
pip-sync requirements.txt

# Upgrade all dependencies
pip-compile --upgrade requirements.in
```

---

## Virtual Environments

Virtual environments isolate project dependencies.

### venv (Built-in, Recommended for Simple Projects)

```bash
# Create virtual environment
python -m venv myenv
python -m venv /path/to/venv

# Activate virtual environment
# macOS/Linux:
source myenv/bin/activate
# Windows:
myenv\Scripts\activate

# Deactivate
deactivate

# Delete virtual environment (just remove the directory)
rm -rf myenv
```

### virtualenvwrapper (Advanced Virtual Environment Management)

**Install:**
```bash
pip install virtualenvwrapper
```

**Configure (add to ~/.zshrc or ~/.bashrc):**
```bash
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/projects
source /usr/local/bin/virtualenvwrapper.sh
```

**Commands:**
```bash
# Create new environment
mkvirtualenv myproject

# Work on an environment
workon myproject

# Deactivate
deactivate

# List all environments
lsvirtualenv

# Remove environment
rmvirtualenv myproject

# Navigate to project directory
cdproject
```

---

## Dependency Management

### requirements.txt (Traditional)

```bash
# Basic format
numpy==1.24.3
pandas>=2.0.0,<3.0.0
requests

# With comments
numpy==1.24.3  # Pinned version
pandas>=2.0.0  # Allow minor updates

# Install from requirements.txt
pip install -r requirements.txt
```

### pyproject.toml (Modern Standard - PEP 621)

```toml
[project]
name = "myproject"
version = "0.1.0"
description = "My awesome project"
requires-python = ">=3.11"
dependencies = [
    "numpy>=1.24.0",
    "pandas>=2.0.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "black>=23.7.0",
]
```

**Install with pip:**
```bash
# Install project
pip install .

# Install with dev dependencies
pip install .[dev]

# Install in editable mode
pip install -e .
```

---

## Development Tools

### Code Formatting

**black (opinionated formatter):**
```bash
# Install
pip install black

# Format file/directory
black myfile.py
black myproject/

# Check without changing
black --check myproject/
```

**Configuration (.pyproject.toml):**
```toml
[tool.black]
line-length = 100
target-version = ['py311']
```

### Linting

**ruff (extremely fast linter - replaces flake8, pylint, etc.):**
```bash
# Install
pip install ruff

# Lint
ruff check .

# Auto-fix
ruff check --fix .

# Format (also a formatter!)
ruff format .
```

**Configuration (pyproject.toml):**
```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I"]  # Enable rules
ignore = ["E501"]  # Ignore specific rules
```

### Type Checking

**mypy:**
```bash
# Install
pip install mypy

# Type check
mypy myproject/

# Type check with stricter settings
mypy --strict myproject/
```

**Configuration (pyproject.toml):**
```toml
[tool.mypy]
python_version = "3.11"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

### Testing

**pytest:**
```bash
# Install
pip install pytest

# Run tests
pytest

# Run with coverage
pip install pytest-cov
pytest --cov=myproject tests/

# Run specific test
pytest tests/test_module.py::test_function
```

### Debugging

**ipdb (IPython debugger):**
```bash
# Install
pip install ipdb

# Use in code
import ipdb; ipdb.set_trace()
```

**pdb (built-in debugger):**
```bash
# Use in code
import pdb; pdb.set_trace()

# Or Python 3.7+
breakpoint()
```

### Profiling

```bash
# Time execution
python -m cProfile script.py

# Line profiler
pip install line_profiler
kernprof -l -v script.py

# Memory profiler
pip install memory_profiler
python -m memory_profiler script.py
```

---

## Useful Commands

### Python Interpreter

```bash
# Start interactive Python
python

# Execute Python code
python -c "print('Hello')"

# Run script
python script.py

# Run module as script
python -m http.server 8000

# Get Python path
python -c "import sys; print(sys.executable)"

# Get site-packages location
python -c "import site; print(site.getsitepackages())"
```

### Environment Variables

```bash
# View all environment variables
printenv

# View specific variable
echo $PATH
echo $PYTHONPATH

# Set environment variable (current shell)
export PYTHONPATH=/path/to/modules

# Add to PATH
export PATH="/path/to/bin:$PATH"
```

### Cleanup

```bash
# Remove Python cache files
find . -type d -name "__pycache__" -exec rm -r {} +
find . -type f -name "*.pyc" -delete

# Remove all installed packages (use with caution!)
pip freeze | xargs pip uninstall -y

# Or better: just delete and recreate venv
rm -rf venv
python -m venv venv
```

---

## Troubleshooting

### Common Issues

**SSL Certificate Errors:**
```bash
# macOS
/Applications/Python\ 3.x/Install\ Certificates.command

# Or install certificates
pip install --upgrade certifi
```

**Permission Errors:**
```bash
# Never use sudo with pip!
# Instead, use virtual environments or:
pip install --user package_name
```

**Module Not Found:**
```bash
# Check Python path
python -c "import sys; print('\n'.join(sys.path))"

# Verify package installation
pip show package_name

# Reinstall package
pip uninstall package_name
pip install package_name
```

**Multiple Python Versions Conflict:**
```bash
# Use specific Python version explicitly
python3 -m pip install package_name
python3.11 -m pip install package_name

# Or use pyenv to manage versions
pyenv versions
pyenv global 3.11.5
```

### macOS Specific

**Xcode Command Line Tools (required for some packages):**
```bash
xcode-select --install
```

**Homebrew Python conflicts:**
```bash
# Unlink Homebrew Python if needed
brew unlink python

# Or use specific version
brew unlink python@3.11
brew link python@3.12
```

### Useful Debugging Commands

```bash
# Check installed packages and versions
pip list

# Check for outdated packages
pip list --outdated

# Verify pip installation
python -m pip --version

# Check which Python is being used
which python
which python3

# Check all Python installations
which -a python
which -a python3
```

---

## Additional Resources

- [[Official Python Documentation](https://docs.python.org/3/)](https://docs.python.org/3/)
- [[Python Package Index (PyPI)](https://pypi.org/)](https://pypi.org/)
- [[Real Python Tutorials](https://realpython.com/)](https://realpython.com/)
- [[pyenv GitHub](https://github.com/pyenv/pyenv)](https://github.com/pyenv/pyenv)
- [[poetry Documentation](https://python-poetry.org/)](https://python-poetry.org/)
- [[uv Documentation](https://github.com/astral-sh/uv)](https://github.com/astral-sh/uv)
- [[ruff Documentation](https://docs.astral.sh/ruff/)](https://docs.astral.sh/ruff/)