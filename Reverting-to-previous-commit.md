This way reverts local changes to the state of the commit:
```
git log
copy hash of commit
git reset --soft <commit hash>
```

David to review this method, I am not sure: 
```
git log
copy hash of commit
git reset --HARD <commit hash>
git add .
git commit -m <message>
git push force
```
