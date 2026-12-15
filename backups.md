## For Git repositories

To check if a git repo can just be deleted (because all the data in the repo is already on GitHub/remote), run the script [here](https://github.com/riceissa/dotfiles/blob/master/.local/bin/check-git-repo-can-be-deleted.sh).
Once that script is installed and available in `PATH`, it can be used like this inside of the root of the Git repo:

```bash
check-git-repo-can-be-deleted.sh
```

If there is no output, that means the Git repo _should_ be safe to delete.
If there is any output, that means that the repo has _something_ (untracked file, uncommitted changes to tracked file, unpushed commits, stashed changes, etc.) that is not in the remote.

If a Git repo needs to be backed up, use the instructions [here](tar.md#moving-a-git-repo-from-one-computer-to-another-while-also-preserving-messy-state-of-directory).

## Copying directories using rsync

This section is for if you want to move a directory from one device to another.

```bash
rsync -avP --dry-run /source/Folder/ /destination/Folder/
```

A few notes:

- I like using trailing slashes for both source and destination, which means "mirror the source right on to the destination". When the source is missing the slash, rsync will just copy the entire Folder into the destination folder, such that you end up with `/destination/Folder/Folder/`.
- The `a` flag turns on archival mode, which turns on a lot of other flags like recursive mode, timestamp preservation, permissions preservation, etc.
- The `v` flag increases verbosity, e.g. I think it will print each thing as it gets copied. I like this so that I know rsync is actually doing stuff instead of getting stuck.
- The `P` flag keeps partially the progress of partially transferred files, in case the command gets interrupted and needs to be restarted. It also shows the transfer progress.

## Syncing up directories

Let's say I have a folder called `Music` on one of my backup drives, and another folder that is also called `Music` on another backup drive.
These folders probably started out the same, and in fact one of them may have been the basis of the other.
Or maybe they're totally unrelated, but they have similar enough subfolder structure.
It would be nice to merge these two folders so that there is just one master music collection.
Also, rsync's usual detection of same files via combination of filename and timestamps may not work since some of the files maybe previously got copied without preserving timestamps; so using checksums to verify which files are the same or different is necessary.
Here's how I've been doing this so far.

First, run the following to find out if there are any files in `/source/Music/` that aren't in `/dest/Music/`, and also to find any conflicts (same filename with different contents):

```bash
# The trailing / in the path is very important
rsync -rci --dry-run /source/Music/ /dest/Music/
```

This makes it possible to review the changes and possibly make some adjustments.
The output will have things like:

```
cd+++++++++  -- new directory, does not exist at dest?
>f+++++++++  -- new file, does not exist at dest
>fcsT......  -- file contents and size differ
>fc.T......  -- file contents differ (same size)
```

If the output is blank, that means `/source/Music/` does not contain anything new.

Then, to actually copy the files:

```bash
# The trailing / in the path is very important
rsync -ai --ignore-existing --progress /source/Music/ /dest/Music/
```

If there are files with the same name (and same or different contents), the version at destination is kept.
Files that are only in source are copied over.
Files that are only in dest are kept.
