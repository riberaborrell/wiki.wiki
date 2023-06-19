## Working with Environments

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
```