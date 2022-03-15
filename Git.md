## Git Configuration
List git configuration
```
git config -l
git config -l --global
git config -l --local
```

Reset git configuration
```
git config --unset-all
```

Set/unset user name and mail. The flag --global writes in ~/.gitconfig and the flag --local writes in .git/config from the repository.
```
git config --global --unset user.name
git config --global --unset user.email
git config --global user.name "username"
git config --global user.email "user@email"
``` 

docs: https://git-scm.com/docs/git-config

## Remotes repositories
List existing remotes
```
git remote -v
```

Change remote url:

https://help.github.com/en/github/using-git/changing-a-remotes-url
```
# from ssh to https
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git

# from https to ssh
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```

## Branches

```
# fetch all remote branches
$ git fetch

# list remote branches
$ git branch -r

# get remote branch locally
$ git checkout -b brach-name

# push local branch to remote (-u or --set-upstream)
$ git push -u origin <branch>
```

## SSH
see: https://help.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh