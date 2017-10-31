To play with exercises you need to set up you git first.

## 1) [Install git](https://git-scm.com/)

## 2) Open console 
- *CTRL+ALT+T* on Linux
- *terminal* application on MacOS
- *GIT BASH* application on Windows

## 3) Set up your local user (local means on your computer)
Type 2 commends, writing your data between brackets *[]*
```
git config --global user.name "[Your Name or nick]"
git config --global user.email "[youremail@here.com]"
```

## 4) Fork repository
**You have to be signed in to github**
- [Enter main exercises repository](https://github.com/mishaszu/html-lesson)
- Fork repository (**Fork** button on top-right corner)
Fork will make your own copy of exercises repository

## 5) Clone your forked repository
- Enter terminal on your computer (point 2)
- Move to directory where you'd like to place repository files
*example*
```
cd Documents/myExercises
```
**cd** is a command that let you change your current directory.
[cd description](http://www.rapidtables.com/code/linux/cd.html
- Clone repository
Type command
```
git clone https://github/mishaszu/html-lesson
```
It will download **html-lesson** files to you current directory creating new directory named **html-lesson**