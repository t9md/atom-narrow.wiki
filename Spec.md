<!-- TOC START min:1 max:3 link:true update:true -->
- [Overview](#overview)
- [Startup flow](#startup-flow)

<!-- TOC END -->

# Overview

- Provider provides items( collection of item ).
- Basically all provider has to provide item which is openable as text file.
  - e.g. Executing command by narrowing command list by `narrow-ui` is **out of scope** of `narrow`.
  - Item has to have `point` field.
  - If provider is **not** bound to single file, item also must have `filePath` field.
- Two kind of provider
  - boundToSingleFile provider: e.g. `scan`, `fold`, `symbols`.
    - Not show project and file header( since all items are from single file ).
    - Basically, this provider can detect non-saved change, and refresh items on did change buffer content.
      - `symbols` provider is exceptional, cannot detect change, need to **save** to make items up-to-date.
  - Not boundToSingleFile provider: e.g. `search`, `atom-scan`, `git-diff-all`.
    - Shows project and file header.
    - Basically, this provider can not detect non-saved change, and refresh items on buffer saved.
- Provider have corresponding, dedicated `narrow-ui`, in other word `narrow-ui` is not shared by multiple provider.
- `narrow-ui` is always **bound** to current active editor.
  - And sync cursor position of active-editor with items on `narrow-editor`.
- `narrow-editor` must be **normal** text-editor.
  - To edit and move cursor exactly same manner as other text-editor.
  - e.g. Must be abled to use [vim-mode-plus](https://atom.io/packages/vim-mode-plus) in `narrow-editor`.
  - I tried different approaches multiple times and failed.
    - https://github.com/t9md/atom-narrow/pull/89
    - https://github.com/t9md/atom-narrow/pull/133
  - Now learned this "must be **normal** text editor" is most prioritized from UX standpoint.

# Startup flow

1. User invoke `narrow:scan`
2. Instantiate Scan provider and instantiate Ui to use for this provider.
3. Open `narrow-editor`( Ui hold narrow-editor and control-bar etc..).
