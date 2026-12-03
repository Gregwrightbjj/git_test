# git_test

Hello Odin!

## What I practiced

I used this project to practice a basic Git workflow. I started with a README, added `hello_world.txt`, edited both files, staged the changes, and recorded the work in commits. I also practiced checking the working tree and reviewing the commit history.

The project history records these milestones:

1. `Initial commit` — added the starting README.
2. `Add hello_world.txt` — added the new text file.
3. `Update README and hello_world.txt` — updated the README and added `what up fool!!` to the text file.
4. `Document Git practice` — documented the Git practice in this README.

## Review a checkpoint

From the cloned `git_test` folder, run these read-only commands to see where you are and what the previous commits contain.

```bash
# Identify your branch and see whether files have local changes.
git status

# Show the last four checkpoints. Each line has a short ID and a subject.
git log -4 --oneline

# Find the commit that added hello_world.txt and see its patch.
git log --diff-filter=A -p -- hello_world.txt
```

If the add commit appears, the patch shows Git recording the file for the first time. Press **q** if you see `(END)` in the pager.

## Stage your own practice edit

Edit and save `hello_world.txt` in VS Code. Compare each command’s output to see the change move from your editor into a local commit.

```bash
# Read the saved changes that are still outside the next commit.
git diff -- hello_world.txt

# Select the saved version for the next commit.
git add -- hello_world.txt

# Review the staged text and check everything that would be committed.
git diff --staged -- hello_world.txt
git diff --staged --name-only

# When the staged list contains only the changes you intend, save a checkpoint.
git commit -m "Update Git practice message"

# Confirm the checkpoint is now at the top of the local history.
git log -1 --oneline
```

The commit is local after this exercise. Use `git status -sb` to see whether it is ahead of your configured GitHub branch.
