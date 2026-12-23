# GitShelf
## Devlog

**Each Quotes below represent the work for one commit.**

> I set up the workspace. Initialized git and created `.gitignore` and `.gitattributes`files

> I got the basic script and repo detection in place. I created a test directory `../GitShelf-test` for testing the git commands as not to mess my working directory. Looked at the difference between the working tree root and git's common directory using this separate test repo and a linked worktree. Using the common directory for GitShelf's data so both worktrees can refer the same records. 

> I added the first reader for git's stash list. The `stash@{n}` position is useful for showing the list but not for remembering a stash, since adding or removing another entry can shift it. I am keeping the full object hash internally instead.

> I started working on the local record store. I wanted to use `flock` for locking files but having some difficulty installing it so decided to go with mkdir to refuse a second process and rmdir on exit. Tested that a failed attempt leaves the existing lock alone.

> I added the counter and refresh logic. Each new stash gets a `GitShelf ID`, while existing ones are matched by their git hash. External changes to the stash list are reconciled when the app runs, and a missing entry is kept in the records rather than silently losing its metadata.

> I added the save command around the git stash push, with an option to include untracked files. The wrapper compares the stash list before and after saving instead of relying only on Git's exit code. That should avoid reporting a new stash when there was nothing to save.

> I fixed a small bug which was making the stash list duplicate itself. I added `rename`, `tags`, `notes` and `text search`. The name and notes belong to GitShelf's record, so changing them do not require rewriting the underlying stash. Tags are normalized to lowercase to avoid treating the same tag written in different cases as two separate tags.

> Preview now separates staged and unstaged changes, and search includes saved file paths. Found an inconsitency in the first diff implementation: the stat interpreted Git pathspec magic while the patch treated paths literally. Both calls now use the same literal-path flag

> I added `apply` with a clean worktree check. The original stash stays in place if applying it fails. I checked the overlap case separatly so the conflict did not affect the rest of the tests. Created `../GitShelf-conflict` for this.

> I started the `archive` and `trash` flow. The important part is creating a recovery ref before removing the native stash entry, otherwise the object may eventually become unreachable. Also added confirmation and a pending marker to keep track of the transition if the operation stops midway

> I added recovery for archived and trashed entries. Trash remembers the previous collection, and pop applies the saved work before moving it to trash. Permanent deletion is a separate operation with explicit confirmation rather than another name for drop.

> I added `doctor` to report duplicate stash objects and incomplete operations. I planned for it in beginning finally adding it now.  Checked both cases by creating a duplicate entry and a test pending marker. The command reports the problem rather than deciding what to delete. 

> I added comparison between stashed snapshots and restore for a selected tracked path. The restore first checks for the paths, then applies it only to the requested path. kept this limited to tracked files and avoided treating a user entered file path as a wildcard.

> Branch restore now starts from the stash base and preserves the saved object. Also caught a mismatch when git was configured to hide untracked files, status could omit a draft that prevented apply. Changed status to explicitly include untracked paths, so it follows the same rule as the guard.

> I started a terminal UI after getting the basic commands in place. Added a list, preview, arrow-key navigation and a scroll window. The layout uses the terminal size to decide how much to show. The edit handler releases the store lock as well as restoring the terminal.

> I connected shortcuts to the existing command functions and added the pager and prompts. The CLI and TUI now share the sesrch filter. The first tag prefix check could match untagged entries when given an empty value. Added a nonempty check and kept ordinary text search unchanged.

> I tightened the terminal layout and finished the command help. Counted how many rows the preview needs instead of quessing, then reused `screen_line` for the table heading and short preview messages. Checked the layout at different terminal sized before moving on. Also updated the `Usage`.

> I build a local installer for `./local/bin`. Copy paste the repeated code from by other github repo as boilerplate.

> I created the `README.md`

> I am preparing the new release v1.0.0 on Github