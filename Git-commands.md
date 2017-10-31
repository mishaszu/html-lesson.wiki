**[]** - mandatory field
**{}** - optional field

## git pull
Download a remote repository to your local machine
```
git pull [remote] [branch]
```
- **[remote]** is a name of your remote repository. Should *origin* by default if you want to pull original repository.
- **[branch]** is a name of the branch you want to download.

## git checkout
Change your current branch to another branch.

*REMEMBER: if you change branch your current files will change to chosen branch files. They aren't deleted. Git will store them on your local machine in different branch.*
```
git checkout {remote} [branch]
```
- {remote} is optional remote name. If you want to download branch from remote repository and use it as current branch. If you omit this section git will look for branch on your local machine.
- [branch] is name of the branch you want to checkout.
** How to checkout to new branch**
```
git checkout -b [branch]
```
- *-b* tells your computer to create new branch
- [branch] is name of the branch you want to create.

## git add

## git commit

## git push