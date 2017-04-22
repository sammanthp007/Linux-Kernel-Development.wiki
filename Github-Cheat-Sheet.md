# git-cheatsheet


Remove last commit from remote git repository
```
git push origin +HEAD^:<name of your branch, most likely 'master'>
```


### Working with remote branch

Push to remote branch
```
git push origin local:remote
```

Delete remote branch
```
git push origin :remote
```