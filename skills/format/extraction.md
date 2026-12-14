# Extracting a spec from code

The goal is a spec of what the code does today. Not what its authors meant, not what the comments say, not what
would be sensible.

## Sources

- **The code is the truth.** Where the code and anything else disagree, the spec follows the code.
- **Docs, comments, READMEs, CLAUDE.md and older specs are context.** They help you understand intent, and they are
  often wrong about facts: a feature described as "deferred" is live, one described as "covered" has no rules, one
  described as "dead" is still wired in. Never let them decide what you spec or skip. (A repo's CLAUDE.md is still
  right about coding conventions.)
- **Tests are evidence.** They show what someone intended, and they are a good source of scenario candidates. Check
  each candidate against the code before using it.
- **Report disagreements.** A comment, a doc or a test that contradicts the code is worth a line in your report to
  the user. Do not settle it silently.

## Reading

- **Names mislead.** Something called a payment service may also issue invoices; something called `validate` may
  also change data. Name parts and flows for what the code does.
- **A class is not a part.** One large class can hold several parts, and several classes can make up one. Ask
  whether the domain would still have this split if the code were organized differently.
- **Read everything in scope with the same care.** Small entry-point files hold rules too.
- **Trace, do not summarize.** Follow each trigger to its end: every handoff, every check, every branch, the error
  paths and the places where something is quietly dropped.

**Signs of a part:** it has its own life (it is created, used, ended); it holds state between operations; many
things depend on it; it owns a queue, a buffer or a loop; it appears in configuration or start-up.

**Not a part:** anything without state or life (write it as a rule); a wrapper, adapter, factory or middleware
(write its effect as a rule on the part it serves); a second code unit doing the same domain job as another (merge
them).

## From mechanism to behavior

Code enforces behavior with mechanisms. Write the behavior and drop the mechanism.

| In the code | In the spec |
|---|---|
| queue | things are handled in the order they arrive; often a handoff |
| lock, mutex | only one at a time |
| signal, event, wait | blocked until something happens |
| guard clause, early return | refused, or silently ignored, unless a condition holds |
| clear, drain | older items are dropped when a newer one arrives |
| timer, sleep | happens after a delay |
| blocking call | one thing finishes before the next starts |
| priority queue | some items go first |
| semaphore, pool | at most N at once |
| buffer and flush | collected, then delivered together |
| retry, backoff | tried again on failure, up to a limit |
| transaction | all of it happens or none of it |
| publish/subscribe | one event reaches several receivers |
| state flag | behavior differs by state |
| thread, task, spawn | things run independently ("in parallel") |
| join, barrier | continues once all have finished |

The same goes for wording:

- A class hierarchy becomes "a kind of X, with N variants".
- A loop or a poll becomes the behavior it produces.
- A data structure becomes what the data means. State is what the system keeps track of, never how it is stored: no
  "dict", "list", "flag", "callback", "handler", "task".
- A flow step is what gets achieved. Resetting a counter or clearing a flag between steps is not a step.

## Order of work

1. **Parts.** List them with what each is, keeps, and how it lives.
2. **Relations.** For each pair that interacts: what passes, in which direction, what triggers it, and which rule
   governs it. Pay most attention to order and concurrency.
3. **Areas.** Group parts that cannot be explained apart. Let the code decide how many there are.
4. **Area files**: parts, rules, flows, handoffs, scenarios.
5. **README**: the area's line in the index, its parts in the table, any invariant you found. A writer agent does
   not edit the README; it returns these to whoever started it.

When extracting several areas, go across them one layer at a time (parts everywhere, then rules and flows
everywhere, then scenarios everywhere) so that everything referred to already exists.

**Invariants** show up as: the same check at every entry point; the same validation repeated in unrelated places; a
rule enforced at a boundary (every outward response strips internal detail); an "always" or "never" comment that
the code really enforces; a constraint whose breach would break several areas.

## Scenarios from code

Write a scenario by running the code in your head with specific inputs. GIVEN is the state you set up, WHEN is the
trigger, THEN is what the code produces: the result, the state change, the side effect. If you cannot point to the
code behind each THEN, do not write it. If you are unsure what the code does in a case, mark it `[open: …]`; do not
guess.

## What a first pass usually misses

- What happens on an error.
- Clean-up on shutdown or when something ends.
- Early returns that drop work without a word.
- Behavior that depends on configuration or environment settings.
- Features that exist but are not wired in (they go under `## Inactive`).
- Edges: empty, missing, first, last.
- What happens when nothing arrives (timeouts).
- What happens when two things arrive at once.
- Order in asynchronous code.

## How much

Core flows get full rules and scenarios. A peripheral utility gets a short description. A spec is normally shorter
than the code it describes; if yours is longer, it is probably restating the code.

While you work, note where the code and the domain disagree about boundaries (one class serving two areas, one
concept spread over three files). The spec follows the domain. Give the notes to the user: they are a map for later
refactoring.

Writing and checking are separate jobs. When the files are written, stop: a reviewer with a fresh context checks
them against the code.
