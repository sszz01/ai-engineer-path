# Git Advanced

> git is a time machine. stop using it like a save button.

**XP: 150** | **Time: 2 days** | **Vibe: 🟢 chill**

## tl;dr

You know `add`, `commit`, `push`. That's like knowing how to drive forward. Now learn reverse, parallel parking, and how to recover from crashing into a mailbox. Interactive rebase, bisect, worktrees, reflog.

## the move

### 1. interactive rebase (45 min)
Clean your commit history before merging. Squash, reorder, reword. Your PRs should tell a story, not look like a crime scene.

### 2. git bisect (30 min)
Binary search through commits to find exactly where a bug was introduced. Insanely useful, barely anyone knows it exists.

### 3. worktrees (30 min)
Work on two branches simultaneously without stashing. Review a PR while you're mid-feature. Game changer.

### 4. reflog (30 min)
The undo button for git. "I deleted a branch and lost everything" — no you didn't. Reflog has it.

### 5. merge strategies (30 min)
Merge vs rebase vs squash merge. When to use each. How merge conflicts actually work.

## resources

1. **"Think Like (a) Git"** (think-like-a-git.net) — The mental model that makes git click. Short. Read all of it. (45 min)
2. **Git Flight Rules** (GitHub: k88hudson/git-flight-rules) — "I did X, how do I undo it?" Every scenario. Bookmark this. (reference)
3. **Oh Shit, Git!?!** (ohshitgit.com) — When things go wrong. Bookmark it. (reference)

## build it (1 hr) — [skip to here]

**Git obstacle course** on a practice repo:
1. Make 5 messy commits, then interactive rebase into 2 clean ones
2. Introduce a bug in commit 3, use `git bisect` to find it automatically
3. Use `git worktree` to work on a second branch simultaneously
4. "Accidentally" delete a branch, recover it from reflog
5. Create a merge conflict on purpose, resolve it cleanly

**Bonus XP (+30):** Set up a git alias that shows a pretty log graph and use it daily.

## you're cooked if you can't...

- [ ] Interactive rebase without sweating
- [ ] Use `git bisect` to find a bug in under 2 minutes
- [ ] Recover a "lost" commit from reflog
- [ ] Explain merge vs rebase vs squash merge
- [ ] Use worktrees to juggle multiple branches
