## Git Configuration
* list git configuration
```
git config -l
git config -l --global
git config -l --local
```

* reset git configuration
```
git config --unset-all
```

* Set/unset user name and mail. The flag --global writes in ~/.gitconfig and the flag --local writes in .git/config from the repository.
```
git config --global --unset user.name
git config --global --unset user.email
git config --global user.name "username"
git config --global user.email "user@email"
``` 
* link to [docs](https://git-scm.com/docs/git-config)



## Remotes repositories
* list existing remotes
```
git remote -v
```

* Change remote url ([docs](https://help.github.com/en/github/using-git/changing-a-remotes-url)): 
1. from ssh to https
```
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```
2. from https to ssh
```
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```

## Branches
* fetch all remote branches
```
git fetch
```
* list remote branches
```
git branch -r
```

* get remote branch locally and track it
```
git checkout branch-name

# OR explicitly specify the remote
git checkout -b branch-name origin/branch-name

# OR using modern git switch
git switch branch-name
```
* push local branch to remote (-u or --set-upstream)
```
git push -u origin <branch>
```

## SSH
* link to [docs](https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)