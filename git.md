# Git cheat sheet

⚠️ marks commands that can permanently delete uncommitted work.

## Undo

| Goal | Command |
| --- | --- |
| Undo the last commit, keep changes staged | `git reset --soft HEAD~1` |
| Undo the last commit, keep changes unstaged | `git reset HEAD~1` |
| ⚠️ Undo the last commit and throw the changes away | `git reset --hard HEAD~1` |
| Undo a commit you already pushed | `git revert <hash>` |
| Unstage a file | `git restore --staged <file>` |
| ⚠️ Discard unstaged changes to one file | `git restore <file>` |
| ⚠️ Discard all unstaged changes in this folder | `git restore .` |
| Add staged changes to the last commit | `git commit --amend --no-edit` |
| Change the last commit message | `git commit --amend -m "New message"` |

`reset` and `--amend` rewrite history. If others already have the commit, use `revert`.

## Branches

| Goal | Command |
| --- | --- |
| Create a branch and switch to it | `git switch -c <name>` |
| Go back to the previous branch | `git switch -` |
| Rename the current branch | `git branch -m <new-name>` |
| Delete a merged branch | `git branch -d <name>` |
| Delete a branch on the remote | `git push origin --delete <name>` |
| Forget remote branches that no longer exist | `git fetch --prune` |
| Copy one commit onto this branch | `git cherry-pick <hash>` |

## Stash

| Goal | Command |
| --- | --- |
| Put changes aside, including new files | `git stash -u` |
| Name a stash | `git stash push -m "half-done login"` |
| List stashes | `git stash list` |
| Bring back the latest and remove it from the list | `git stash pop` |
| Bring it back but keep it in the list | `git stash apply` |

If `pop` hits a conflict, the stash is kept, so nothing is lost.

## Look around

| Goal | Command |
| --- | --- |
| See staged changes | `git diff --staged` |
| Draw the branch history | `git log --graph --oneline --decorate --all` |
| Find who last changed lines 10 to 20 | `git blame -L 10,20 <file>` |
| Find commits that added or removed some text | `git log -S "some text"` |
| Show a file as it was in another commit | `git show <hash>:path/to/file` |

## Tidy up before you push

| Goal | Command |
| --- | --- |
| Squash, reorder or edit the last 3 commits | `git rebase -i HEAD~3` |
| Stop a rebase and go back to where you started | `git rebase --abort` |
| Preview which untracked files would be deleted | `git clean -nd` |
| ⚠️ Delete them | `git clean -fd` |
| Push rewritten history without overwriting commits you haven't fetched | `git push --force-with-lease` |

## Get lost work back

Committed work is usually recoverable, even after `reset --hard` or a deleted branch.

```sh
git reflog                  # find the commit from before things went wrong
git branch rescue <hash>    # put a branch on it
```

Git keeps unreachable entries for 30 days by default, so don't wait too long. Uncommitted changes aren't in the reflog.

## Read more

- [Merge or rebase?](https://devarmory.org/guides/git-merge-vs-rebase/)
- [Fixing "detached HEAD"](https://devarmory.org/errors/git-detached-head/)
- [Fixing "rejected, non-fast-forward"](https://devarmory.org/errors/git-push-rejected-non-fast-forward/)
