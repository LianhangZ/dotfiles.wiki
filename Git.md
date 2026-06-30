- `<...>` Required, Placeholder; `[...]` Optional, Omit; `(...)` Required, Grouping.

# [2.5 Working with Remotes](https://git-scm.com/book/ms/v2/Git-Basics-Working-with-Remotes)

`origin` - default name of the server.


# [`branch`](https://git-scm.com/docs/git-branch/2.13.7)

```
git branch [--set-upstream | --track | --no-track] [-l] [-f] <branchname> [<start-point>]
```

- `--set-upstream`: acts like `--track`.
- `-t` or `--track`: Set up `branch.<name>.remote` and `branch.<name>.merge`.
  - how to check `branch.<name>.remote` and `branch.<name>.merge`? `git config branch.main.remote # origin` and `git config branch.main.merge # refs/heads/master`.

<!-- --- -->

<!-- Use `-d` or `-D` option, `<branchname>` will be deleted. -->

<!-- Use `-r` together with `-d` to delete remote-tracking branch. -->

<!-- - `git branch dev main`: `branchname=dev`, `startpoint=main`. -->
<!--   - `git branch dev a1b2c3d`: `startpoint=a1b2c3d`. -->
<!--   - `git branch dev HEAD~3`: `startpoint=HEAD~3`. -->

---

```
git branch [--color[=<when>] | --no-color] [-r | -a]
	[--list] [-v [--abbrev=<length> | --no-abbrev]]
	[--column[=<options>] | --no-column] [--sort=<key>]
	[(--merged | --no-merged) [<commit>]]
	[--contains [<commit]] [--no-contains [<commit>]]
	[--points-at <object>] [--format=<format>] [<pattern>…​]
git branch -a
* master                                  # local branchname=master
  remotes/origin/HEAD -> origin/master    # remote branchname=origin/master
  remotes/origin/master
```

- `-a` or `--all`: List **remote-tracking** branches and **local** branches.

<!-- --- -->

<!-- - `-f` or `--force`: (Without `--force`, `git branch` refuses to change an existing branch.) Reset `<branchname>` to `<startpoint>`. -->
<!-- - `-m` or `--move`: Rename a branch. -->
<!-- - `-v` or `-vv` or `--verbose`. -->

<!-- ``` -->
<!-- * master aabbccd [origin/master] Created Branch (markdown) -->
<!-- ``` -->


# [remote](https://git-scm.com/docs/git-remote)

```
git remote [-v | --verbose]
origin  git@github-main:LianhangZ/dotfiles.wiki.git (fetch)
origin  git@github-main:LianhangZ/dotfiles.wiki.git (push)
```

```
git remote set-url [--push] <name> <newurl> [<oldurl>]
# git remote set-url origin git@github-main:LianhangZ/dotfiles.git
```


# [config](https://git-scm.com/docs/git-config)

```
git config [<file-option>] --get-colorbool <name> [<stdout-is-tty>]
git config branch.master.remote   # origin
```
