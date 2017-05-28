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
Git add:  
``` 
git add -- folder //adds folder
git add -A //stages All
git add . //stages new and modified, without deleted
git add -u //stages modified and deleted, without new 
```  
Push local branch to remote:   
``` git push -u origin <branch> ```
