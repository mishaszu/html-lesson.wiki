**[]** - mandatory field
**{}** - optional field

*REMEMBER: the descriptions are not fully documented commands. Some of them are more complex and have more options. I introduce you just basics to start work with the repository. To find more check out [git documentation](https://git-scm.com/doc) or [stackoverflow git](https://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide)

## git clone
Download repository to your computer creating new folder
```
git clone [url]
```
- [url] is a link to the repository

## git status
Show you your current branch and status of your work.
```
git status
```

## git pull
Download changes from a remote repository to your local machine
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
- {remote} is optional remote name. If you want to download branch from a remote repository and use it as current branch. If you omit this section git will look for a branch on your local machine.
- [branch] is a name of the branch you want to check out.
** How to checkout to new branch**
```
git checkout -b [branch]
```
- *-b* tells your computer to create new branch
- [branch] is a name of the branch you want to create.

## git add
Add changed files to prepare next commit.
*Without add, commit won't save your changes*
```
git add -A
```
- *-A* will add everything that has changed since the last commit.

## git commit
Create new stage/log in your repository history saving your progress.
```
git commit -m "[message]"
```
- *-m* tells your computer you want to put message in terminal (otherwise you will be moved to VIM or Nano)
- [message] is a short description of changes you made. It will make easier to check your repository's history.

## git push
Push your local committed changes to remote repository
```
git push [remote] [branch]
```
- [remote] is a name of the remote repository. By default, you should enter *origin*.
- [branch] is a name of the branch you want to push to remote.