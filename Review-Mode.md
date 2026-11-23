# Review Mode

In review mode the sandbox works on a copy of your project folder, and you decide which changes come back.

An agent in a sandbox normally changes your project folder directly. In review mode it changes a copy. Nothing reaches the project until you take it over.

## Turn it on

```sh
boxquell new mybox --workspace . --review    # at creation
boxquell review mybox on                     # later
boxquell review mybox off
```

The form for a new sandbox in the app offers review mode too.

## Look at the changes

```sh
boxquell review mybox                        # what the sandbox changed
boxquell review mybox --diff src/cart.js     # how one file differs
```

In the app, the **Review** tab of the sandbox shows the changes file by file and line by line.

## Take over or discard

| Command | What it does |
|---|---|
| `boxquell review mybox --apply` | Take all changes into the project |
| `boxquell review mybox --apply src/cart.js` | Take only the files named |
| `boxquell review mybox --discard` | Undo all changes in the copy |
| `boxquell review mybox --discard src/cart.js` | Undo only the files named |
| `boxquell review mybox --bring` | Bring what changed in the project meanwhile into the copy |

In the app you do the same all at once or per file.

## Files that changed on both sides

Files that you changed in the project meanwhile are marked, and can be brought into the copy. A file that both sides changed is shown as such, and you decide which version wins.

## What is compared

The whole folder is copied, so the sandbox has its dependencies and the repository's data too. Only project files are compared: what the project's ignore files leave out, and `.git` itself, never show up as changes.

> [!NOTE]
> Commits an agent makes in the copy stay in the copy. The changed files come over, the history does not.

Review mode combines well with [[Tasks]]: let an agent work in the background, then look at the result.

Next: [[Tasks]] | [[Snapshots and Templates]] | [[Sandboxes]]
