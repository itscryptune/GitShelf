# GitShelf

A git stash manager written in Bash

GitShelf makes it easier to keep track of your stashes. You can give them names, add tags and notes, pin important ones, search through them and move them to an archive or trash without losing the saved changes.

It works with the existing Git stashes and gives each one a stable ID.

## Installation

You will need Bash 4.4+, Git 2.35+ and standard GNU command line utilities. You can use Linux, WSL or Git Bash on Windows.

Download or clone the repository, open a terminal in the project folder and run:
```bash
bash install.sh --local bin/gitshelf
```

The installer puts QuizLang in `~/.local/bin`. If the command is not found, run:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

Check the installation:
```bash 
gitshelf --version
```

You can also run it without installing:
```bash
bash bin/gitshelf --help
```

## Usage

Save your changes and list your stashes:
```bash 
gitshelf save "Login change"
gitshelf list
```
Rename a stash, add a tag or not, and pin it:
```bash 
gitshelf rename 001 "Login fix"
gitshelf tag 001 important
gitshelf note 001 "Finish validation later"
gitshelf pin 001
```
Search your stashes or look at the changes:
```bash
gitshelf search tag:important
gitshelf inspect 001
gitshelf diff 001
```
Apply a stash without removing it or instead restore changes to a particular tracked file
(run these as alternatives, on a clean tree):
```bash 
gitshelf apply 001
gitshelf restore 001 -- story.txt
```

To view the IDs use `gitshelf list` <br>
To include untracked files when saving, add `--include-untracked`

Archive and trash
```bash
gitshelf archive 001
gitshelf list --archived
gitshelf unarchive 001
gitshelf drop 001
gitshelf list --trash
gitshelf recover 001
``` 
These commands ask for confimation where needed. 

To Work with a different repository
```bash 
gitshelf --repo ../project-name list
```

## Disclaimer

Gitshelf is under development yet. Currently all `cli` commands and working is completed. I am working on `tui`. You can try it using `gitshelf` or `gitshelf tui`. It works when your the terminal size is above min required. Currenlty its not every ui and i am improving it .