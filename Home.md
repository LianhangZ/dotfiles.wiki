# Git

## [`branch`](https://git-scm.com/docs/git-branch/2.13.7)

Use `-d` or `-D` option, `<branchname>` will be deleted.

Use `-r` together with `-d` to delete remote-tracking branch.

- `git branch dev main`: `branchname=dev`, `startpoint=main`. `git branch dev a1b2c3d`: `startpoint=a1b2c3d`. `git branch dev HEAD~3`: `startpoint=HEAD~3`.

---

- `-f` or `--force`: (Without `--force`, `git branch` refuses to change an existing branch.) Reset `<branchname>` to `<startpoint>`.
- `-m` or `--move`: Rename a branch.
- `-t` or `--track`: Set up `branch.<name>.remote` and `branch.<name>.merge`.
- `--set-upstream`: acts like `--track`.

---

- `ip a`
- ``