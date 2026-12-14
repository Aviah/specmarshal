---
name: bootstrap
description: Write behavior specs for existing code - one area, or a whole system. Use to start using specs in an existing codebase, to spec an area before changing it, or to produce the full contract for a port or rebuild.
argument-hint: <area or feature to spec | "all">
---

# Bootstrap

What to spec: $ARGUMENTS

Specs are written when they are needed. One area, extracted just before it changes, is the normal case. The whole
system at once is the heavy case, for a port, a rebuild or a large refactor: for that, follow
[full-system.md](full-system.md).

Load the `specmarshal:format` skill first if its content is not already in your context. If the repo has no
`.specs/` directory, set it up as described in `${CLAUDE_PLUGIN_ROOT}/skills/format/repo-setup.md`.

## One area

1. **Draw the boundary.** Say in a sentence what the area covers. Find its code by tracing from the entry points
   that trigger it; do not go by directory names. Read `.specs/README.md` and any neighboring area files so that you
   reuse their parts and names and do not claim what they own.
2. **Write.** Spawn the `specmarshal:spec-writer` agent with: the area's name and one-sentence scope, where its code
   is, the neighboring area files, and anything the user said about it. It writes `.specs/<area>.md` and returns its
   notes. For a small area you may write it yourself, following
   `${CLAUDE_PLUGIN_ROOT}/skills/format/extraction.md`.
3. **Review.** Spawn the `specmarshal:spec-reviewer` agent on the new file: the spec on its own, across files, and
   against the code in both directions. Fix what it finds and have it look again. If findings remain after three
   rounds, stop repeating and include them in your report. The writer does not review its own work.
4. **Update the README.** Add the area to the index with its prefix, add its parts to the table, add any invariant
   the extraction uncovered, and move the area out of "Not yet specified" if it was listed there.
5. **Report.** Tell the user what the area covers and what you found on the way: anything surprising in the
   behavior, any comment, doc or test that contradicts the code, every `[open: …]` marker, and anything inactive.
   An extracted spec describes the system as it is, so there is nothing to approve, but the user should read it:
   it is the first time this behavior is written down.

If the extraction was started by `specmarshal:change`, return to it. The new spec appears on that change's review
page under "New specs for existing behavior".

## Several areas at once

Writers working in parallel each claim the behavior on their shared boundary, and the duplicates are expensive to
untangle afterwards. Whenever two or more writers will run at the same time, write and verify scope notes first, as
described in steps 4 and 5 of [full-system.md](full-system.md), and delete them once the areas are written and
reviewed. Writers that run one after another need none: each reads what the previous one wrote.
