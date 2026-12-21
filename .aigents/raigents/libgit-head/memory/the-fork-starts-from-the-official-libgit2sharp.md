---
name: the-fork-starts-from-the-official-libgit2sharp
description: "Magnus chose the official LibGit2Sharp as the fork's base, not Octopus Deploy's fork"
metadata:
  node_type: memory
  type: project
  originSessionId: af2f292f-e41e-4b7a-8c05-46aaa8272a3f
  modified: 2026-12-21T09:41:05.479Z
---

The fork starts from the official `libgit2/libgit2sharp`, not from Octopus Deploy's fork. Magnus, 2026-12-21, on
[Create the fproj](cloyt:topic?id=119c475124f542f98711453a1c55fae6&entry=1): "I don't mean fork the octopus version, I
mean fork the real public one."

**Why:** they gave no reason there. Aigents had recommended starting from Octopus's code.

**How to apply:** track `upstream`. Octopus's few changes for libgit2 1.9 are MIT licensed and can be taken over one by
one. The known problems to solve are in [[topics-on-libgit2sharps-limitations]].
