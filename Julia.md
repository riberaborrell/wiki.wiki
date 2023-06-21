## Working with Environments
https://github.com/riberaborrell/wiki/wiki/_new
docs: https://pkgdocs.julialang.org/v1/environments/

```
# check packages
using Pkg
Pkg.update()
Pkg.status()

# remove packages
Pkg.rm("PackageName")

# clean default environment
rm ~/.julia/environments/v1.9/Manifest.toml 
rm ~/.julia/environments/v1.9/Project.toml

# activate already existing virtual environment
activate .
```

## Revise package
```
# load file name and track future changes
includet(filename)
```