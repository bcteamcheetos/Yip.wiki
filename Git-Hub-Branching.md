# Important GitHub/Branching Commands

A git repo is a tree. A branch is just a stack. You can create multiple branches as copies of existing branches. 
The main branch is the 'root', called main.

To create a new branch, git branch "branch name". Even after entering this command we are still on the main branch.
HEAD is used to track what branch we are on. To switch to a new branch, run "git checkout <branch name>".

Whenever you run git checkout <branch>, you are moving HEAD to the last commit of the specified branch. The names of
the branches are simply shortcuts for the last commits of those branches.

ALWAYS create a git pull request and have someone review before making a major change to main.

Great Short Video On Branching
[Branching](https://www.youtube.com/watch?v=oFYyTZwMyAg)

**Branch Commands**

1. Git branch "branch name"
2. Git checkout "branch name"
3. Merge new branch in main, git merge "branch name"
4. To delete a local branch, git branch -d "branch name"
5. Delete remote branch (on GitHub) from local, git push origin --delete "branch name" --delete
6. Git branch(to see what branch you're working on)