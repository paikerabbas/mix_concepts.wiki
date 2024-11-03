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


When you want to have all the changes or commits from one branch to another then use the git rebase.
Git rebase add all the changes from the feature branch to the end of the main branch.


When you want to create a new merge commit with all the changes use the git merge.


What is a rebase?

Re-comitting all commits of the current branch onto a different base commit.

What are the main differences between merge and rebase?

merge executes only one new commit. rebase typically executes multiple (number of commits in current branch).
merge produces a new generated commit (the so called merge-commit). rebase only moves existing commits.
In which situations should we use a merge?

Use merge whenever you want to add changes of a branched out branch back into the base branch.

Typically, you do this by clicking the "Merge" button on Pull/Merge Requests, e.g. on GitHub.

In which situations should we use a rebase?

Use rebase whenever you want to add changes of a base branch back to a branched out branch.

Typically, you do this in feature branches whenever there's a change in the main branch.


References:-
https://stackoverflow.com/questions/804115/when-do-you-use-git-rebase-instead-of-git-merge

