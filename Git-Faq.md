Basic Questions 

How to checkout code using http/https url ? 

     git clone http://github.com/ursjega/jega   

How to checkout code specific branch using http/https url?

    git clone http://github.com/ursjega/jega  -b 1.2   


How to revert the a single file  changes ? 

     git checkout filename 

How to revert the all changes ? 

     git reset --hard 


How to update the source code ? 

    git fetch 

How to commit the source code ?

     git add <changed file name>
     git commit  -m "Message for commit" 
     git push 


How to clean the local untracked files ?

     git clean -fd

  


How to ignore the local or unwanted changes while commit ? 

How to  switch to other branch without losing changes of the current branch ? 


How to delete the branch in remote repo ? 

    git push origin --delete branch-name 

How to merge  the branch manually  ?

    git checkout 1.2 
    git fetch origin
    git merge origin/1.0
    incase any conflict run command git mergetool 
    git push origin 1.2
