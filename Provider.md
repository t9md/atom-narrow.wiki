<!-- TOC START min:1 max:3 link:true update:true -->
- [`scan`](#scan)
- [`search`](#search)
- [`atom-scan`](#atom-scan)
- [`fold`](#fold)
- [`git-diff`](#git-diff)
- [`git-diff-all`](#git-diff-all)
- [`bookmarks`](#bookmarks)
- [`symbols`](#symbols)
- [`project-symbols`](#project-symbols)
- [`linter`](#linter)
- [`select-files`](#select-files)

<!-- TOC END -->


# `scan`

![scan](https://raw.githubusercontent.com/t9md/t9md/cdc34f614b268515ed2daa41273c1af3710a5ae2/img/atom-narrow/provider-scan.gif)

- Scan current editor( use `editor.scan` under the hood )
- It use first narrow query as search term( first word separated by white-spaces on query text ).
- Rest of include and exclude(`!` starting word) queries are treated as normal filter query.
- To make this exceptional query handling obvious by eye, use different syntax grammar highlight for first query(= scan term).

# `search`

![search](https://raw.githubusercontent.com/t9md/t9md/7bdb1df52193d2a2fede2d3d5ab381afa7e3aa89/img/atom-narrow/provider-search.gif)

- Search by `ag`( you need to install `ag` by yourself).
- Need to install [ag](https://github.com/ggreer/the_silver_searcher) by yourself.

# `atom-scan`

![atom-scan](https://raw.githubusercontent.com/t9md/t9md/cdc34f614b268515ed2daa41273c1af3710a5ae2/img/atom-narrow/provider-atom-scan.gif)

- Similar to `search` but use Atom's `atom.workspace.scan`.

# `fold`

![fold](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-fold.gif)

- Provide fold-starting rows as item.
- Can change fold level to show up on `narrow-editor` by
  - `narrow-ui:fold:increase-fold-level`
  - `narrow-ui:fold:decrease-fold-level`

# `git-diff`

![git-diff](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-git-diff.gif)

- Show `git-diff` for current active-editor. Info source is core `git-diff` package.

# `git-diff-all`

![git-diff-all](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-git-diff-all.gif)

- Show all modified state file across project.
- If you are comfortable with this provider, you don't need `git-diff` at all( like me ).

# `bookmarks`

![boorkmarks](https://raw.githubusercontent.com/t9md/t9md/cdc34f614b268515ed2daa41273c1af3710a5ae2/img/atom-narrow/provider-bookmarks.gif)

- Info source is core `bookmarks` package
- This is toy, I don't use `bookmarks` feature heavily.

# `symbols`

![symbols](https://raw.githubusercontent.com/t9md/t9md/cdc34f614b268515ed2daa41273c1af3710a5ae2/img/atom-narrow/provider-symbols.gif)

- Provide symbols for current file.
- Useful to quick previewing function definition on same file.

# `project-symbols`

![project-symbols](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-project-symbols.gif)

- Provide project-wide symbols information by reading `tags` file.

# `linter`

![linter](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-linter.gif)

- Use message provided by [linter](https://atom.io/packages/linter) package.

# `select-files`

![select-files](https://raw.githubusercontent.com/t9md/t9md/b754d1adbcb3ea8801c213d6a3220c149cd07a4c/img/atom-narrow/provider-select-files.gif)

- This is provider for other provider which is used to select files.
- Can start from clicking folder icon at control-bar.
- Available for provider which is not boundToSingleFile( e.g. `search`, `atom-scan` ).
