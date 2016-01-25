# Git Things

<img src="https://imgs.xkcd.com/comics/git.png" title="If that doesn't fix it, git.txt contains the phone number of a friend of mine who understands git. Just wait through a few minutes of 'It's really pretty simple, just think of branches as...' and eventually you'll learn the commands that will fix everything." alt="Git">

## Git Status

`git status`

Do this often and check your branches and commits.

## Getting Code

If your local repository is virginal and devoid of any code, just clone the repo:

`git clone git@github.com:AllAboutCircuits/C-BISCUIT.git`

Nuff said.

If you want to update the code on your end checkout the right branch (`git checkout branch-name`) and do a `git pull` or somewhat equivalently, `git fetch` + `git merge`. You should do this before making changes to code so you don't get conflicts or duplicate someone else's work.

## New Features (for people with write access)

Don't develop anything on the master branch. That is the pristine and purdy place where all _Kid Tested, Dev Approved_ (TM) code goes. Instead, if you want to make a change or add a feature, create a new branch and check it out.

`git checkout -b my-cool-new-feature`

After doing your changes, commit them, push them, and then create a pull request to master on Github.

```
git commit -m "messages to tell peeps wut's up"
git push -u origin branch-name # -u is a flag that tells git to push upstream
```
[Pull Request Page](https://github.com/AllAboutCircuits/C-BISCUIT/pull/new/master)

Remember, don't do a `git merge` with master from the CLI. Pull requests let us approve changes as a group before they go live.

Once everything is happily merged, you can delete your branch locally and remotely.

`git branch -d branch-name     # local`
`git push origin :branch-name  # remote`

## Creating Empty Branches
This can be useful if you want to more strictly isolate your feature from other parts (so you don't accidentally work on something off-branch)

http://bitflop.com/tutorials/how-to-create-a-new-and-empty-branch-in-git.html

## Remove Local Branches no Longer on Remote
[From Stack Overflow](http://stackoverflow.com/questions/7726949/remove-branches-no-longer-on-remote)

`git branch -D $(git branch --merged)` works by removing branches that have been merged.
`git remote prune origin` will prune branches not on the remote.

## Get right to the top level of any Git repository

`cd $(git rev-parse --show-toplevel)`

This could easily be wrapped into an alias like `git-root` in .bashrc.


