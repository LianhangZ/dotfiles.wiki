# [2.5](https://git-scm.com/book/ms/v2/Git-Basics-Working-with-Remotes)

`origin` is default name of the server.

# [`branch`](https://git-scm.com/docs/git-branch/2.13.7)

Use `-d` or `-D` option, `<branchname>` will be deleted.

Use `-r` together with `-d` to delete remote-tracking branch.

- `git branch dev main`: `branchname=dev`, `startpoint=main`.
  - `git branch dev a1b2c3d`: `startpoint=a1b2c3d`.
  - `git branch dev HEAD~3`: `startpoint=HEAD~3`.

---

- `-a` or `--all`: List remote-tracking branches and local branches.

```
* master                                  # local branchname=master
  remotes/origin/HEAD -> origin/master    # remote branchname=origin/master
  remotes/origin/master
```

- `-f` or `--force`: (Without `--force`, `git branch` refuses to change an existing branch.) Reset `<branchname>` to `<startpoint>`.
- `-m` or `--move`: Rename a branch.
- `-v` or `-vv` or `--verbose`.

```
* master aabbccd [origin/master] Created Branch (markdown)
```

- `-t` or `--track`: Set up `branch.<name>.remote` and `branch.<name>.merge`.
- `--set-upstream`: acts like `--track`.

# [remote](https://git-scm.com/docs/git-remote)

- `set-url`
- `show`: with `-n` option, the remote heads are not queried with `git ls-remote <name>`.
