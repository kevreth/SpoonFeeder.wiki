. checkout main, if not already in it:

    git checkout main
    
. Pull main

    git pull
    
. create and checkout a new branch, title should be <issue number>-<one-word-description>

    git checkout -b 31-cypress
    
. push the branch

    git push --set-upstream origin 31-cypress

. create a new *draft* pull request in github for the new PR

    Title as "<issue number>-<one-word-description>"
