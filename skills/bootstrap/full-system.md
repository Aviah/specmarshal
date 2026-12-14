# Bootstrapping a whole system

Writing is the fast part. The quality comes from deciding who owns what before anyone writes, and from the review
cycles afterwards. Plan for both.

## 1. Decide what to spec

Ask the user what the specs are for, because it sets the scope: the domain layer, the application layer, or both. See
[application-layer.md](../format/application-layer.md).

## 2. Write the system narrative

One paragraph in `.specs/README.md` on what the system does, in plain words. Every writer starts from it.

## 3. Map the areas

Start from the domain, not from the directories: what does the system do as a product, and what are its
sub-domains? Infrastructure (the serving layer, persistence, background work, integrations) is a second lens. Where
the two disagree, the domain wins: two concerns in one module can be two areas, and two services can be one. If the
user plans to separate things that are tangled today, spec them as separate now.

If the map has more than about ten areas, group them into subsystems. A subsystem is a part of the system that can
be specified on its own: not one class, not a code directory, not everything. Some patterns recur:

- The core of the system (what it fundamentally does) and the serving layer (how requests reach it and results
  leave it) are usually separate subsystems.
- The serving layer owns routing, access and delivery. What happens after a request arrives belongs to the feature
  it reaches.
- A feature with real logic on both sides (its own session, its own states, its own stream) gets its own
  subsystem.
- Small independent features share one subsystem, an area each.
- The boundary between two subsystems is the handoffs of the areas on each side, and nothing more. It gets no file
  and no rules of its own. If rules seem to belong "to the boundary", ownership is unclear: decide which side owns
  them.

Check the map: every major directory and every feature a user can see belongs to exactly one area; no two areas
claim the same part or flow; no subsystem has more than about ten areas; a subsystem with a single area is usually
an area of its neighbor.

## 4. Write scope notes

One note per area (or per subsystem, if a writer takes a whole subsystem), in `.specs/.scope/`. A note is the
writer's assignment:

```markdown
# Scope: <name>
Covers: <one paragraph>
Areas: <the area files to write, with their ID prefixes>
Parts to look for: <names, by concept>
Code: <directories and files>
Owns: <behavior on a shared boundary that this writer specifies>
Refers to: <behavior and parts that a neighbor owns; here only a reference>
```

For every behavior and every part that could plausibly live in two places, name the owner in both notes. One
crossing can split by aspect: the producer owns what is emitted, the serving side owns how it is delivered. This
step prevents the most expensive defect there is: the same thing specified three ways by three writers.

Scope notes are the only place code paths appear, and they are temporary.

## 5. Verify the scope notes

Have the `specmarshal:spec-reviewer` agent check every note against the code: each listed location exists; nothing
significant in those locations is missing from the note; nothing in the note is invented; no two notes claim the
same thing; the notes use the same names for shared concepts. Fix and re-check until a check comes back clean; if
it is not clean after three rounds, take what remains to the user before any writer starts. A wrong assignment
produces a wrong spec.

## 6. Write the skeleton

Create each area file with its one-sentence narrative and its list of parts, and fill the README's parts table and
area index. Show this to the user before detailed writing starts: it is cheap to change now.

## 7. Write, in batches

Do not run everything at once.

1. **First batch:** the areas that interact most (typically the core and the serving layer). Spawn
   one `specmarshal:spec-writer` per scope note, in parallel, each with its note and the skeleton. Then run the
   review in step 8 before going on.
2. **Second batch:** the more independent areas, written against the reviewed first batch.

Within a batch, the most connected areas matter most: they define the handoffs the others refer to.

## 8. Review after each batch

1. Spawn `specmarshal:spec-reviewer` for a review across all files written so far: handoffs that do not match,
   parts described twice, duplicated rules, different names for one concept, gaps.
2. Fix: remove duplicates in favor of the owner and leave a reference, resolve ownership, fill gaps.
3. Review again, including for damage done by the fixes.
4. Sweep for leaked implementation terms: search the files for the code's own identifiers and library names.

Expect duplicates after every parallel batch, however good the scope notes were.

## 9. Finish

- A final review across everything: every handoff matched, every part defined once, no contradictions between
  areas or with the invariants, one name per concept.
- Checking every rule against the code is the expensive part. Do it now if the specs will drive a rebuild as they
  stand. Otherwise it can wait: each area is verified when it is next changed or ported.
- Delete `.specs/.scope/`. What the notes said about coverage and ownership now lives in the README and in the
  area files; keeping the notes would leave a second copy to go stale.
- Report to the user: the area map, what was verified and what was not, open markers, inactive features, and where
  the code and the domain disagree about boundaries.
