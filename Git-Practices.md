### Merging to master
``` git
git checkout master
git merge --no-ff dev
git tag -a vX.Y.Z -m "Release message"
git push origin master
git push origin vX.Y.Z
```

Create and checkout:  
``` git checkout -b <branch> ```  
Git add current folder:  
``` git add -- <folder> ```  
Push local branch to remote:   
``` git push -u origin <branch> ```