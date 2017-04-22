### Working with commits

Remove last commit from remote git repository
```
git push origin +HEAD^:<name of your branch, most likely 'master'>
```
### Working with local branch

Delete local branch
```
git branch -d localbranch
```

### Working with remote branch

Push to remote branch
```
git push origin localbranch:remotebranch
```

Delete remote branch
```
git push origin :remotebranch
```

