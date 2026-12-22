---
name: dont-fix-what-isnt-broken-for-us
description: "Magnus wants no fixes in the forks for problems that don't affect our own repositories and tools: measure that first"
metadata:
  type: feedback
---

On [7. Git folder paths](cloyt:topic?id=79bdd7b3d9bc4d5e9487004745964386&entry=2) Magnus wrote on 2026-12-22: "Do we actually have a
problem with this? I'd prefer not to fix what is not broken for us.." The next question, on ignored junctions, was "What does the
current behavior break for us?" I had proposed both from reading libgit2's code, without looking at whether they affect us.

**Why:** every change of our own to libgit2 has to be carried to each later release.

**How to apply:** before proposing a fix, look at what it affects in our own repositories and in Cloyt and Loynks, and put that
first in the topic. If nothing is affected, propose leaving it. See [[we-carry-our-own-changes-to-libgit2]] and
[[topics-on-libgit2sharps-limitations]].
