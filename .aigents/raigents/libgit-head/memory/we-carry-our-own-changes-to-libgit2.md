---
name: we-carry-our-own-changes-to-libgit2
description: "Magnus's yes to changing libgit2's C code in a third fork, where it is, and on what terms it was asked"
metadata:
  type: project
---

Since 2026-12-21 there is a third fork, of libgit2 itself: `C:\Dev\libgit2`, from `mlidbom/libgit2`, with `upstream` set to
`libgit2/libgit2`. Magnus said yes on [3. May we change libgit2 itself?](cloyt:topic?id=01ee50b7bc934d0caf62062a3a98c32c).

**Why:** some of LibGit2Sharp's problems, such as ignored junctions and a submodule's `ignore` setting, are in libgit2's C code,
and no release fixes them.

**How to apply:** what Magnus agreed to is a few small changes, each a commit of its own on top of an official release, so that
moving to the next release, security releases above all, stays cheap. `libgit2sharp.nativebinaries` then builds from our fork
through its submodule. Our branch is `maint/v1.9-compze`, which starts at v1.9.8: libgit2's CI runs only for `main` and
`maint/*`, so a branch for a later release needs a name like that too. Magnus means the fprojs to be nested: libgit2sharp, below it nativebinaries, below that libgit2. See
[[topics-on-libgit2sharps-limitations]].
