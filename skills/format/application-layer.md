# The application layer

A system has two layers of behavior.

- The **domain layer** is what the system keeps track of and how that behaves. You find it by looking for concepts:
  parts, their state, the rules on them. Most area files describe this layer.
- The **application layer** is what the system offers to the outside: the operations that people and other systems
  can invoke. You find it by listing entry points: routes, commands, sockets, message consumers, scheduled jobs.

Spec them separately when the system has a real outward surface. Decide first which layers the work needs: the
domain layer for a refactor of the internals, the application layer for an API redesign, both for a rebuild.

## How application specs relate to domain specs

An application spec points at domain specs and never restates them: an operation "starts the checkout flow (see
lending.md)". Domain specs never point back. If the domain spec does not exist yet, describe what the operation
sets off in a sentence of prose and mark it `[open: domain spec missing]`.

Group operations into areas by what the consumer is trying to do, not by which domain area they touch. An
application area is an ordinary area file: each operation is a topic heading under "Rules", what is said about it
below is written as rules with IDs, and its scenarios are written as usual.

## What to say about an operation

Use what applies; most operations need only a few of these.

- **What it starts.** The domain rule or flow it triggers, and what is passed in.
- **Who may call it.** Identity, role or ownership. Domain rules say what happens; this says who can make it happen.
- **How the consumer interacts.** One of: a command (changes state, confirms), a query (returns data, changes
  nothing), a submission (accepted into a longer process), a stream (a connection delivering events over time), a
  conversation (several turns sharing a session), a job (a handle now, the result later), sign-in and credentials,
  or an inbound call from another system (webhook, queue, schedule).
- **Accepted now, decided later.** Where the answer is only "received", say what "accepted" means and how the
  consumer learns the outcome: by asking again, by a callback, on a stream, or never.
- **Jobs.** The states (accepted, running, complete or failed) and how progress is tracked.
- **Subscriptions.** Which events are delivered, how they are filtered, and what happens when the consumer
  disconnects.
- **Messages the system sends.** Whether delivery is guaranteed or best effort, whether an answer is expected, and
  what happens when the recipient is unavailable.
- **How fresh returned data is.** *Current*: reflects everything completed before the request. *Recent*: may lag by
  a stated bound. *Snapshot*: as of a stated moment.

Freshness is worth the effort. It records how tightly each operation is tied to the domain's live state, and in a
port it shows which reads may move behind a copy or a queue ("recent") and which may not ("current").
