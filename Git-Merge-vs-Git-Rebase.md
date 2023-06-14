<img width="889" alt="image" src="https://github.com/paikerabbas/mix_concepts/assets/58086987/71e26adb-5653-48c2-af79-ee8f4de85558">


master --> m1 --> m2 \
feature --> (created from m2)f1 --> f2 


inside master branch (want to have all the changes of feature branch into matser branch)
```git
git merge feature
git merge feature(need to check what is the diffrence in this to below one)
git merge --squash feature (This will squash all the commits into one and then merge this into master)
```

Now you need to give this commit a meaningful name
git commit -m "feature merged into master"

```git
git log 
"feature merged into master"
"m2"
"m1"
```


------


Now we are in feature branch
```git
git rebase master
```




