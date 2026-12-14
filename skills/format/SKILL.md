---
name: format
description: The SpecMarshal spec format - what a behavior spec contains, how rules, flows and scenarios are worded, how IDs work, and how files under .specs/ are laid out. Load before reading, writing or reviewing any file in .specs/.
user-invocable: false
---

# The spec format

A spec says what a system does, as someone outside it could observe. It never says how the code does it. Specs have
two readers: product people, who own the behavior and approve changes to it, and developers and agents, who
implement it. Write every line so the first group can read it.

## What belongs in a spec

- **Behavior only.** If the implementation could change without anyone outside noticing, a sentence that mentions
  it is about implementation: leave it out. No class, function, file, framework or data-structure names.
- **Enough to rebuild from.** A team with a different stack and only the specs should arrive at the same
  observable behavior.
- **The present.** Spec files say what is true now. History lives in version control and in review pages.
- **Nothing invented.** Every statement traces to code that does it or to a need someone stated. "Might be useful"
  is not a reason.

Which side is right depends on the direction of work. When a spec is extracted from existing code, the code is the
truth, and the spec records what it really does, bugs included. When a change is designed, the approved spec is the
contract and the code must meet it.

## Files

```
.specs/
  README.md     the map: what the system is, invariants, parts table, area index
  <area>.md     one file per area
  reviews/      one review page per change
```

Keep area files flat until there are about ten. Then group them as `.specs/<subsystem>/<area>.md`, give each
subsystem its own README, and keep the narrative, the invariants and a subsystem index in the top one.

The README is for navigation. It never restates what an area file says. Its template and the first-time setup of a
repo are in [repo-setup.md](repo-setup.md).

## The model

Specs use seven terms.

- **Part.** Something the system keeps track of that has an identity: a loan, an invoice, a ledger. A part is
  defined by what it is (one sentence), what it keeps (its state, in domain words), its life (when it begins and
  ends) and how many there are. Name it for the concept, never for a class. Something with no state and no life of
  its own is not a part: a calculation is a rule, and a helper in the code is nothing at all.
- **Rule.** One checkable statement of behavior.
- **Invariant.** A rule that holds across the whole system. Invariants live in the README. An area rule that
  contradicts one is wrong.
- **Flow.** The path from a trigger to an end state, through several steps.
- **Handoff.** The point where one area has finished its share of the work and another carries on. The sender does
  not wait for a result. Reading another part's state is not a handoff.
- **Scenario.** A concrete example, with real values, that pins a rule down.
- **Area.** A set of parts that cannot be explained without each other. One area, one file.

**Area boundaries.** If one part cannot act without another responding, they are in the same area. If they only
meet at a handoff, they are in different areas. Split a file that is too big to hold in your head; merge two files
that keep pointing at each other. A reader of one area file should understand that area without opening another.

**Define once.** Each part and each rule is stated in full in exactly one place, the area where it is most central.
Anywhere else, use a short reference: the name, the piece of state that matters here, and a pointer. A part whose
own area has no spec yet is referred to as "<Part> (not yet specified)", in area files and in the README's parts
table, until that area is written.

**Flows across areas** are read by following handoffs: the "handoff out" of one area matches the "handoff in" of
the next, word for word in what is passed. There are no separate cross-area documents.

## Area file layout

```markdown
# <Area name>

<One sentence: what this area does.>

## Parts
### <Part>
<What it is, in one sentence.>
- Keeps: <state, in domain words>
- Life: <when it begins, when it ends>
- How many: <per what>

### <Part defined elsewhere> (see <other-area>.md)
Used here: <only the state that matters in this area>

## Rules
### <Topic>
**<PREFIX>-R1** <rule>

## Flows
### <Flow name>
<One sentence: what it achieves.>

- Starts when: <checkable condition>
- Ends with: <checkable outcome>

1. <step>

## Handoffs
- In: <from area> → <what arrives>
- Out: → <to area>: <what is passed>

## Scenarios
### <PREFIX>-S1 <Title>
Verifies: <rule IDs>
- GIVEN ...
- WHEN ...
- THEN ...

## Inactive
```

Leave out a section that would be empty. The list markers matter: without them, a rendered page runs the lines of
a scenario together.

## Rules

A rule takes one of these shapes:

| Shape | Use it for | Example |
|---|---|---|
| plain statement | something that always holds | A fine is at most $10.00. |
| When *event*, … | a reaction to something happening | When a copy is returned, its loan becomes returned. |
| While *state*, … | something that holds during a state | While a loan is active, no fine exists for it. |
| Where *option*, … | behavior that exists only if an optional feature is on | Where SMS is enabled, reminders are also sent by text. |
| If *unwanted case*, then … | a refusal, an error, an edge case | If the member has 5 active loans, then the checkout is refused. |

A state and an event can combine: "While …, when …, …".

- **One rule per statement.** A rule that needs a paragraph is several rules.
- **Plain present tense**, in the words of the domain.
- **Checkable.** Words such as "appropriate", "gracefully", "reasonable" or "timely" hide a decision nobody made. If
  you cannot say how to check a rule, rewrite it.
- **The right shape.** "When" is for events and "While" is for states. "If … then" is only for unwanted cases, never
  for normal behavior.
- **Positive by default, absences when they surprise.** Say what happens. But when the system does *not* do
  something a reader would assume (no retry, a silent discard, nobody told), write that down as a rule. Readers fill
  gaps with sensible defaults, and models do it more than people.
- **Order and timing are behavior.** What must finish before what, what happens one at a time, what waits for what,
  what is dropped when something newer arrives. These rules are the ones most often missing.
- **Group rules by topic**, each topic under its own heading.

## IDs

Every rule and every scenario has an ID: an area prefix, `R` or `S`, and a number. `FINE-R3` is a rule and
`FINE-S2` is a scenario. Invariants use the prefix `SYS`. The README's area index lists each area's prefix.

- A number is never reused. When a rule is removed, its number retires with it.
- Changing a rule's wording or its values keeps its ID. Replacing it with a different rule, or splitting it, gives
  new IDs.
- IDs are what review pages, tests and other areas refer to, so they must stay stable.

## Scenarios

```markdown
### FINE-S1 Three days late is charged for one day
Verifies: FINE-R1, FINE-R3
- GIVEN a loan of "Oliver Twist" to Ana, due 2026-03-10
- WHEN the copy is returned on 2026-03-13
- THEN a fine of $0.25 is charged to Ana, unpaid
```

Further conditions and outcomes go on lines that start with AND.

- **Concrete values.** Names, amounts and dates. A scenario that repeats its rule in GIVEN/WHEN/THEN words pins
  nothing down; one with values has exactly one possible outcome.
- **Every scenario names the rules it verifies.** If you cannot name one, the scenario does not belong.
- **A scenario claims no more than its rules state.** If a THEN line needs behavior that no named rule gives, a rule
  is missing.
- **Every rule has at least one scenario**, and one for each branch of its behavior. Boundaries (the last value that
  passes, the first that fails) are the most useful ones.
- A stated absence gets a scenario too: THEN nothing is sent.

## Flows

- Open with one sentence, then "Starts when" and "Ends with". Both must be checkable: "the invoice is finalized",
  not "the invoice is ready".
- Number the steps. Each step is something observable, in a plain sentence, and may cite the rule that governs it.
  Internal housekeeping is not a step.
- Steps run in order unless the words say otherwise: "In parallel: …", "For each …", "Repeat until …", "Once all …".
- Add a line under a step only where it matters: what must hold for it to run, what holds after it, what happens if
  it fails.
- A failure that takes one step stays inline ("If the card is declined, the flow ends with the order unpaid."). A
  path that goes its own way for more than one step is its own flow.

## Markers and inactive features

- `[open: <question>]` marks a known gap that someone must answer.
- `[unverified]` marks a statement that may not be true.

Put a marker right after the statement it applies to. Every marker shows up on the review page as a question, and a
spec is not done while one remains unanswered.

Behavior that exists in the code but cannot be reached (nothing triggers it) goes under `## Inactive`, with what it
would do and why it is inactive. It is neither written as a live rule nor forgotten.

## More

- [extraction.md](extraction.md): turning existing code into a spec.
- [review-lenses.md](review-lenses.md): the defects to look for, and what "done" means.
- [application-layer.md](application-layer.md): specs for what a system offers to the outside (APIs, jobs, streams).
- [repo-setup.md](repo-setup.md): the README template and first-time setup of a repo.
- [example/](example/README.md): a small worked example: two areas, a behavior change and a port.
