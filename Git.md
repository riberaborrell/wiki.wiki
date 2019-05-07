#### Git Configuration
Reset git configuration
```
git config --unset-all
```
The flag --global writes in ~/.gitconfig and the flag --local writes in .git/config from the repository.

Unset user name and mail
```
git config --global --unset user.name
git config --global --unset user.email
``` 

Set user name and mail
```
git config --global user.name "username"
git config --global user.email "user@email"
``` 

docs: https://git-scm.com/docs/git-config

#### Remotes repositories
List existing remotes
```
git remote -v
```

Change remote url
```
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```