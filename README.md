# Git Practice Playground

A tiny repo for practicing the basic GitHub workflow.

## First time

```bash
git clone https://github.com/daviiidle/git-practice-playground.git
cd git-practice-playground
```

## Practice loop

1. Check the current state:

   ```bash
   git status
   git log --oneline
   ```

2. Edit `message.txt`.
3. See what changed:

   ```bash
   git diff
   ```

4. Save the change locally:

   ```bash
   git add message.txt
   git commit -m "Update practice message"
   ```

5. Upload it:

   ```bash
   git push
   ```

6. On another computer, download changes:

   ```bash
   git pull
   ```

## Mini challenge

Create a new file called `favourite-food.txt`, add one line, commit it, and
push it to GitHub. Then edit it on GitHub.com and use `git pull` to bring the
change back down.

## Useful commands

```bash
git status                 # What changed?
git add .                  # Stage changes
git commit -m "Your note"  # Save a snapshot
git push                   # Upload commits
git pull                   # Download and merge commits
git log --oneline          # See commit history
```
