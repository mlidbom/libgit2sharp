---
name: publishing-our-packages
description: "How our LibGit2Sharp packages are named, versioned and published, and why commits of only my own files say [skip ci]"
metadata:
  type: project
---

We publish to the Compze feed, `https://nuget.deskmancer.com/index.json`, when a tag of our own is pushed: upstream's latest version raised by one, with `-compze.N`, such as `0.32.1-compze.1` for `libgit2sharp` and `2.0.325-compze.1` for `nativebinaries`. Those first two have upstream's code unchanged.

**Every push to `master` runs the whole CI,** 55 jobs in `libgit2sharp`.

**CI also fails a test that leaves a native handle unreleased,** which a plain `dotnet test` doesn't notice. Before pushing, run the
tests with `-p:ExtraDefine=LEAKS_IDENTIFYING` as `.github/workflows/ci.yml` does. In Git Bash write `-p:`, since it mangles `/p:`.

**How to apply:** end the message of a commit that changes only `.aigents` with a line `[skip ci]`. Never put a version tag on
such a commit: GitHub would skip the publishing run too. libgit2 itself publishes nothing: see
[[we-carry-our-own-changes-to-libgit2]].

**Tell loynks-head before publishing `LibGit2Sharp` with another base version,** such as `0.32.2-compze.1` or `0.33.1-compze.1`.
Loynks asks for `[0.32.1-compze.4, 0.32.1)`, to keep out the official package, which has the same id. A new base makes NuGet warn
in Cloyt until Loynks has released a version that admits it (loynks-head, 2026-12-22). Another `0.32.1-compze.N` needs nothing.
