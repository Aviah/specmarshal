# The review page

One page per change, written for the person who approves the behavior. Assume they have not opened the repo and
will not. They need to learn what will be different, see exactly which statements change, and know what they are
being asked to decide.

## Content

Use these sections, in this order. Drop a section only where noted.

```markdown
# Review: <the change, in a few words>

<date> · requested by <who> · **status: awaiting approval**

## In short
<Two to four sentences in plain language: what is different for the people using the system, and why.>

## What changes
### <Area>
**Changed rule <ID>**
> Before: <the full previous text>
>
> Now: <the full new text>

**Added rule <ID>**
> <the text>

**Removed rule <ID>**
> Was: <the text> Why it goes: <one sentence>

<The same for scenarios and flow steps. A scenario may be summarized in a sentence with its values.>

## Corrections to the spec
<Only when a spec turned out to be wrong about what the system already does. Show each correction before and after.
Say that these are not changes in behavior.>

## New specs for existing behavior
<Only when an area had no spec and one was written for this change. Say that it describes what the system already
does, link the file, and list anything in it the approver may not expect.>

## What stays the same
<Rules and areas that were checked because the change could have touched them, one line each, with the consequence
if there is one ("unchanged, but reached two days later").>

## Parts and areas
<A new area or part, or a behavior or part that moved from one area to another. "No change." otherwise.>

## Questions
<Each open question, the assumption made, and what changes if the answer is different. Every [open: …] and
[unverified] marker in the changed areas appears here. "None." otherwise.>

## To approve
Reply "approved", or say what should be different. No code changes until this is approved.
```

Rules for the content:

- Quote rule text in full, before and after. Never describe a change to a rule without showing both.
- Use the plain words of the specs. No file paths, no code, nothing about how it will be built. The one exception
  is a port's "In short", which has to name what is replaced by what.
- "What stays the same" is not padding. It tells the approver what was considered, and it is where surprising
  side effects show up.
- A port or refactor says "no behavior changes" in the status line and has its own sections; see
  [porting.md](porting.md).
- The status line moves through: awaiting approval, approved (by whom, when), implemented; or rejected.
- When the page is written after the code already changed (see the sync skill), the last section reads: "The code
  already behaves this way. Reply "approved" to keep it, or say what should be different."

Two complete pages are in [the example](../format/example/specs/reviews/).

## Format

The format comes from the "Review format" line in the repo's `CLAUDE.md`. Without one it is `markdown`. A request
can override it for one change ("review as html").

- **markdown.** Write `.specs/reviews/<YYYY-MM-DD>-<slug>.md`. Tell the user the path.
- **html.** Write the markdown file as above, then render it into `.specs/reviews/<YYYY-MM-DD>-<slug>.html` using
  [review-template.html](review-template.html): keep the template's styles, fill its placeholders, and use the
  `before` and `now` blocks for changed text. The HTML file is self-contained, so it can be sent to someone as it
  is.
- **artifact.** Write the markdown file as above. If tools for publishing a Claude artifact page are available in
  this session, ask the user before publishing (it sends the content outside the machine), then publish the page in
  the HTML form and give them the link. When they tell you people have commented, read the comments with the same
  tools and treat them as feedback. If no such tools are available, say so and fall back to html.

The markdown file is always written: it is the record of the change. Whether review pages are committed to the
repo is the team's choice.
