### Working with commits

Remove last commit from remote git repository
```
git push origin +HEAD^:<name of your branch, most likely 'master'>
```

Merge one change from an old branch to a new one
```
git checkout master
git checkout Feature 
git pull 
git merge master --no-commit --no-ff

# Analyze the changes that will be merged into your Feature
git commit 
git push
```


### Working with local branch

Leave your current branch as is, create and checkout a new branch and keep all your changes
```
git checkout -b <new-branch>
```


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
