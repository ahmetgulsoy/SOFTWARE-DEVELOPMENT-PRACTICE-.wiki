# Git Experiments

During this week, I experimented with some basic Git commands to better understand how Git works.

## 1. Basic Git Workflow

I cloned my repository to my local machine and created a `test.txt` file.

```bash
touch test.txt
git add .
git commit -m "Add test file"
git push
```

This helped me understand the basic flow:

`Working Directory → Staging → Local Repository → Remote Repository`

## 2. Checking Changes with `git diff`

I added a new line to `test.txt` and used:

```bash
git diff
```

This showed me the changes that were not staged yet.

I also tried:

```bash
git diff --staged
```

to see the changes that were already added to the staging area.

## 3. Undoing Changes

I experimented with `git restore` by making an incorrect change and then undoing it:

```bash
git restore test.txt
```

I also tested:

```bash
git restore --staged test.txt
```

This removes the file from the staging area without deleting the changes from the working directory.

## 4. Working with Branches

I created a new branch:

```bash
git switch -c test-branch
```

Then I made a change, committed it, switched back to `main` and merged the branch:

```bash
git switch main
git merge test-branch
```

This helped me understand how changes can be developed separately and then merged into the main branch.

## 5. Git Remote

I used:

```bash
git remote -v
```

to see which remote repository my local repository is connected to.

This helped me understand the relationship between my local repository and the GitHub repository.

## 6. Git Fetch vs Pull

I also experimented with `git fetch` and `git pull`.

```bash
git fetch
```

updates the remote-tracking information in my local repository without merging the changes into my current branch.

On the other hand:

```bash
git pull
```

fetches the changes and then integrates them into my current branch.

The main difference I understood is that `fetch` lets me inspect the remote changes before integrating them, while `pull` does both steps together.