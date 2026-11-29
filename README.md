# git_test

Hello Odin!

## What I practiced

I used this project to practice a basic Git workflow. I started with a README, added `hello_world.txt`, edited both files, staged the changes, and recorded the work in commits. I also practiced checking the working tree and reviewing the commit history.

The project history records these milestones:

1. `Initial commit` — added the starting README.
2. `Add hello_world.txt` — added the new text file.
3. `Update README and hello_world.txt` — updated the README and added `what up fool!!` to the text file.
4. `Document Git practice` — documented the Git practice in this README.

## Commands

The repository does not keep a transcript of every terminal command, so the sequence below is a reproducible example of the commands for this workflow, not a claim that every file edit was typed with these exact shell commands.

```bash
# Start tracking the project and create the initial README commit.
git init
printf '# git_test\n' > README.md
git add README.md
git commit -m "Initial commit"

# Add the hello_world file and commit it.
touch hello_world.txt
git add hello_world.txt
git commit -m "Add hello_world.txt"

# Edit the files, then stage and commit both changes.
printf '# git_testHell\nHello Odin!\n' > README.md
printf 'what up fool!!\n' > hello_world.txt
git add README.md hello_world.txt
git commit -m "Update README and hello_world.txt"

# Check for uncommitted changes and inspect the commit history.
git status
git log --oneline

# After editing the README with the practice notes, save that update.
git add README.md
git commit -m "Document Git practice"
```
