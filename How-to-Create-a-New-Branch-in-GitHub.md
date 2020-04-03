1. Open the Windows command prompt to locate your project folder directory.
2. Open GitBash.
3. Change the current GitBash directory to the directory containing your local project.
4. Clone the branch you wish to merge to(generally master)<br>
$git clone http://githubclonelink
5. Change to new directory from cloned branch.<br>
$cd new branch(master) - this is the directory
6. Initialize new branch if necessary<br>
$git init
7. Check out the new branch you wish to create.<br> $git checkout -b new branch
8. Set new branch to track upstream.<br>
$git branch --set-upstream-to=origin/branch(master) new branch <br>
(this action prevents potential merge conflicts or errors such as: no tracking information available for this branch)
9. You can now pull from cloned branch into new branch.

Authored by Daniel Plummer 4-30-2020
