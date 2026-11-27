# Planning Ticket Lifecycle

*Created: 2026-09-03*

## Abstract — read this first

**The one-line version.** An open planning ticket is named for the branch
its work lands on, its priority and its place in the queue —
`main_1-3_Name_DevPlanTicket.md` — and lives in `DevTickets/openTickets/`.
When its work is implemented, both prefixes are replaced by a `YYYYMMDD_`
calendar stamp — the date the implementation landed — and the file moves to
`DevTickets/archive/`, with an immutable copy in `DevTickets/archive/.deepArchive/`.

**What this document is.** The naming and filing rules for planning
tickets: `DevPlan*.md`, `DevPlanTicket*.md`, `CorPlan*.md`, and anything
else that plans work rather than describing how the code works.

**Why it exists.** A ticket's filename is the only signal most readers
ever see. Without a rule, "is this still open?" can only be answered by
reading the whole document and then guessing, and "which one do I pick up
next?" can only be answered by reading all of them. Two prefixes answer
both from the filename alone, and neither can rot: one records a date that
already happened, the other is rewritten on purpose whenever the order
changes.

**What you will find.** Two states and the one transition between them,
where `DevTickets/` lives and why it is private, the branch prefix and the
priority-and-rank prefix an open ticket carries, the branch line every
ticket states inside it, what the date stamp means, the commit messages a
finished ticket owes, the short tickets plans are made from and the loop that turns
them into plans, what the rule does *not* cover, and roadmaps: how several developers
share one goal, with a role in each ticket's name (§2.4, §8).

**Who it is for.** Anyone — human or agent — who writes, ranks, or
finishes a ticket.

**What you need to do with it.** Give every new ticket its two prefixes
when you create it (§2) and a branch line inside it (§3). Stamp and move it, and deep-archive a copy (§4.1), as part
of the commit that implements it (§5), not as a later tidy-up, and deliver
one commit message, used in every repository that changed (§5.1). Close the short
ticket it came from in the same change (§6).

```mermaid
graph LR
    W["Owner's request<br/>DevTickets/shortTickets/name.md"] --> A["DevTickets/openTickets/<br/>main_1-3_Name_DevPlanTicket.md<br/><i>open, ranked</i>"]
    W -->|"plans updated"| CU["DevTickets/archive/.closedUserTicket/<br/>YYYYMMDD_name.md<br/><i>closed request</i>"]
    A -->|"Ticket review<br/>re-ranks the piles"| A
    A -->|implemented| S["DevTickets/archive/<br/>YYYYMMDD_Name_DevPlanTicket.md<br/><i>done</i>"]
    S -->|"copied in the same change"| H["DevTickets/archive/.deepArchive/<br/>YYYYMMDD_Name_DevPlanTicket.md<br/><i>deep-archived: never edited</i>"]
    S -->|"a link may be corrected,<br/>nothing else"| S

    classDef here fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
    class S here;
```

---

## 1. The two states

| State | Where it lives | Filename |
|---|---|---|
| **Open** — planned, in progress, or partly done | `DevTickets/openTickets/` | ranked: `<branch>_<priority>-<rank>_<Name>_DevPlanTicket.md` |
| **Implemented** — the work described is done | `DevTickets/archive/` (the history ticket) and `DevTickets/archive/.deepArchive/` (its deep-archived copy) | stamped: `<YYYYMMDD>_<Name>_DevPlanTicket.md`, the same name in both |

There is no third state. A ticket that turns out to be wrong, or that is
superseded by another, is archived the same way — the stamp records when
it stopped being live work, and the document itself says why.

`DevTickets/` holds those two directories, `shortTickets/` for the
requests plans are made from (§6), `Roadmap/` when several developers share a
goal (§8), and a `README.md` saying how they work together. Nothing else, and no ticket sitting loose at that level —
that is a filing mistake, not a state.

### 1.1 Where `DevTickets/` lives

`DevTickets/` is the planning surface of one project, and it is **private**:
it is the record of how the work is decided, which is nobody's business but
the people doing it. A project keeps it in one of its own private
mounts, under `.agent/.local/`, in the mount that holds how its work gets
done, so that installing or cloning the product does not hand a user sixty
internal plans, most of them about work that was dropped.

Each project's own spec says where its `DevTickets/` sits. Everything below
is written as `DevTickets/…` and means "wherever that project put it".

## 2. The two prefixes an open ticket carries

```
DevTickets/openTickets/<branch>_<priority>-<rank>_<Name>_DevPlanTicket.md
```

**`<branch>` is the branch the ticket's work lands on**, spelled exactly as
Git spells it, and `main` when nothing else applies. It is always written
out: a filename without it is a filing mistake, not a shorthand for `main`.
A field that disappears when the answer is ordinary is harder to read — by
eye and by script — than one that always says the same kind of thing, and
half the point of the prefix is that a directory listing sorts one
workstream together. §2.3 says what it is for, and §3 the line inside the
ticket that must agree with it.

**`<priority>` is `1` or `2`.** Nothing else is a valid priority.

| Priority | Meaning |
|---|---|
| `1` — **prioritary** | Work to pick up now. A red build, a data-loss path, a wrong answer the user acts on, or something explicitly asked for. |
| `2` — **stand-by** | Real work, correctly analysed, not now. Large designs, speculative proposals, and small polish that nothing is waiting on. |

**`<rank>` is the ticket's position in its own priority's pile**, counted
from 1. The two piles are numbered independently, so `1-4` and `2-4` both
exist; the priority digit decides between them first, and the rank only
orders tickets within one pile.

Counting per pile rather than across both is what keeps the rank short: a
pile must reach ten tickets before the rank needs two characters, and a
pile that long is itself the problem to fix. When it happens, `1-10` is
correct and needs no new rule.

### 2.1 How the numbers change

1. **On creation**, a ticket is appended to the end of its pile: its rank
   is that pile's current length plus one. Nothing is renumbered, and the
   author does not have to argue for a position.
2. **On a Ticket review**, both piles are re-ranked by priority and
   importance, tickets move between piles, and the ranks are compacted so
   each pile runs 1..N with no gaps. This is the only thing that changes a
   rank, and it is expected to happen often.

A rank is a current judgement, not a commitment or a delivery order. A
ticket ranked `2-5` is not bad work: `2` is a scheduling claim, not a
quality one.

### 2.2 Referring to a ticket from another document

Because ranks move, **name a ticket by its short name in prose** —
`AppendCloneMode`, not `main_1-2_AppendCloneMode_DevPlanTicket.md`. A
ranked filename written into running text is wrong at the next review, and
nothing will tell you. The same holds for a link's visible words: link to
the file, but let the words say `AppendCloneMode`.

Write the full ranked path only in an actual Markdown link, where a
reader clicks it and a broken one is visible. Those are the paths the
`grep` in §5 is there to catch.

### 2.3 What the branch prefix is for

```
DevTickets/openTickets/memory-dev_1-2_VerifyHonesty_DevPlanTicket.md
```

Several tickets usually form one line of work developed together on a
branch of its own, and the reader needs to see that from the filename,
before opening anything. The branch name does that job and one more: it
says where the work lands, which is the fact that is most expensive to get
wrong and that nothing else catches.

**Why the branch, and not a name of its own.** An earlier version of this
rule used a short topic prefix (`memDev-`) that each project invented for
itself. It named the same groups the branches already named, spelled
differently, so a reader had to learn the mapping and an author had to
keep two names in step. The branch is a name Git already knows and the
ticket already states inside itself.

The prefix says which workstream a ticket belongs to and where its commits
go. It says nothing about priority and it never replaces the rank: the two
piles are ranked as §2.1 describes, and one branch's tickets can sit at
any rank in either pile.

Like the rank, the branch prefix is dropped when the ticket is archived
(§5) — by then the branch has merged and the grouping has stopped being
live.

### 2.4 A role, for a ticket on a roadmap

```
DevTickets/openTickets/<branch>_<priority>-<rank>_<ROLE>_<Name>_DevPlanTicket.md
DevTickets/openTickets/HT-BETA_1-4_DEV1_DvcBackend_DevPlanTicket.md
```

A ticket that a roadmap lists (§8) carries a third segment after its rank: the **role** that holds it, `ORX` or
`DEV<n>`. Several people working towards one goal need to see from a directory listing whose lane a ticket is in, the
same way the branch shows its workstream (§2.3).

- **Within one role, the rank is the order of work.** Between roles the rank says nothing about who waits for whom:
  the roadmap's table does.
- **Only a ticket on a roadmap carries a role.** A ticket with no role is on no roadmap, and a reader can tell the two
  apart from the name alone.
- **The role is dropped on archiving**, with the branch and the rank (§5). The archived name is
  `<YYYYMMDD>_<Name>_DevPlanTicket.md` as for any ticket, so anything that reads archived names is unaffected.

## 3. The branch a ticket's work lands on

Every ticket states, directly under its `*Created:*` line, the branch its
implementation lands on — the same branch its filename carries (§2.3). The
two must agree: the filename is what a directory listing shows, the line is
what a reader sees inside the document, and a ticket that says two
different things is worse than one that says neither.

```markdown
*Created: 2026-09-12*

*Branch: memory-dev*
```

`*Branch: main*` is the common case and is still written out. Silence is
not the default — a reader must not have to infer a branch from the
absence of one.

**Why it is in the ticket and not only in someone's head.** A ticket is
picked up weeks after it was ranked, often by someone who was not in the
conversation that decided where the work goes. Committing a workstream's
change to the wrong branch is cheap to do and expensive to unpick, and
nothing in the filename, the diff, or the test suite catches it.

The line records where the work lands, not where the ticket file itself is
edited. It is set when the ticket is written and changes only if the
project moves the workstream; when a branch merges and the work continues
on the main branch, say so by editing the line, not by leaving a branch
name that no longer exists.

## 4. What the stamp is

`YYYYMMDD`, no separators — the date the implementation landed.

It is **not** the date the ticket was written. That is the `*Created:
YYYY-MM-DD*` line under the title, which is set once at authoring time and
never rewritten (see [DOCSTYLE.md](../documentation/DOCSTYLE.md) §6). An archived ticket
keeps that line: the two dates are different facts, and a ticket that was
planned in August and shipped in September should say so on both counts.

Neither date is ever edited afterwards. If the work needs revisiting,
that is a new ticket, which may link back to this one.

### 4.1 History ticket and deep-archived ticket

An archived ticket is kept in two forms, written in the same change:

| Form | Where | May be edited |
|---|---|---|
| **History ticket** | `DevTickets/archive/` | Only to correct a link whose target moved. Nothing else: not a word, not a date, not a typo. |
| **Deep-archived ticket** | `DevTickets/archive/.deepArchive/`, same name | Never, links included. |

**Why two.** A ticket links to other tickets and specs, and those move:
their own archiving renames them. A link that is never corrected rots, and
a reader following it lands nowhere. A ticket whose text is corrected even
once is no longer the record of what the plan said when the work closed.
The history ticket is the one readers follow, so its links are kept
working. The deep-archived copy is the record, so nothing touches it. The
two only ever differ in their links, which makes any other change easy to
see with a plain `diff`.

A project that adopts this rule starts it on the day it adopts it: tickets
archived before then have no deep copy, and are history tickets.

## 5. The transition

In the same commit that finishes the work — the
`<branch>_<priority>-<rank>_` prefixes come off, the stamp goes on:

```bash
git mv DevTickets/openTickets/<branch>_<priority>-<rank>_<Name>_DevPlanTicket.md \
       DevTickets/archive/<YYYYMMDD>_<Name>_DevPlanTicket.md
```

```bash
mkdir -p DevTickets/archive/.deepArchive
cp DevTickets/archive/<YYYYMMDD>_<Name>_DevPlanTicket.md DevTickets/archive/.deepArchive/
```

Then fix any link that pointed at the old path
(`grep -rn "<Name>_DevPlanTicket"`): in living documents, in open
tickets, and in history tickets, where it is the one edit allowed (§4.1).
Never in `archive/.deepArchive/`, and never in a closed short ticket.

The rank is dropped rather than kept because it is a position among the
tickets that are *still open*. Once the work ships, that position has no
comparison set left to mean anything against. The branch goes for the same
reason — it has merged — and the ticket's own `*Branch:*` line still
records where the work landed for anyone who needs to know.

Stamping is part of the implementing change, not a follow-up: a ticket
whose work has shipped but whose filename still says "open" is exactly
the wrong answer to the first question the filename is there to answer.

### 5.1 Deliver the commit messages

Finishing a ticket includes writing **one commit message** and using it
unchanged in **every repository the change touched** — the project's own,
and each mounted configuration repository that changed. They are separate
Git repositories and they commit separately, but the message is the same
in all of them (the project's `AgentConduct.md` §2 says how it is
written), so a reader following any one of them finds the whole change
described.

Deliver it as text in the report that closes the ticket, once, followed
by the list of repositories it goes with. A reader who
was away from the work should be able to read the message and know what
landed, without opening the diff.

Whether to commit is the owner's call unless the owner asks for it. A
repository that is private and read-only is a third case again: a push
there reaches every project that mounts it, so it is never bundled with
the project's own commit.

## 6. Short tickets — the request a plan comes from

A planning ticket is the analysed form of something somebody asked for. The
unanalysed form is a **short ticket**: a few lines from the project's owner
saying what they want, in their own words, filed in
`DevTickets/shortTickets/` under a plain descriptive name.

| State | Where it lives | Filename |
|---|---|---|
| **Open** — asked for, not yet carried into the plans | `DevTickets/shortTickets/` | plain: `<name>.md` |
| **Closed** — the plans now say what it asked for | `DevTickets/archive/.closedUserTicket/` | stamped: `<YYYYMMDD>_<name>.md` |

A short ticket carries no priority, no rank and no branch line. It is a
request, not queued work: ranking it, reconciling it with what is already
planned, and deciding which tickets it changes is the job it triggers, not
a job for the person writing it.

**Closing one follows the planning-ticket rules exactly** (§5): the stamp is
the date the request was satisfied, the move happens in the same change that
satisfies it, and the file is never edited afterwards. It is the record of
what was asked for, in the words it was asked in; rewriting it to match what
was built would destroy the only independent account of the two. A request
that is refused or dropped is closed the same way — the stamp says when it
stopped being live, and the plans, or the answer given at the time, say why.

A request made in conversation rather than in a file is the same thing.
Write it down and file it, or the record of what was asked for lives only in
a chat log.

### 6.1 The loop

```mermaid
graph LR
    U["Owner"] -->|"writes a request"| S["shortTickets/<br/>name.md"]
    S -->|"owner says: do it"| O["openTickets/<br/>plans created, split,<br/>re-ranked or retired"]
    S -->|"work done, same change"| C["archive/.closedUserTicket/<br/>YYYYMMDD_name.md"]
    O -->|"implemented"| A["archive/<br/>YYYYMMDD_Name_DevPlanTicket.md"]
```

1. **The owner emits a short ticket.** It says what they want in whatever
   words come naturally. It is not analysed, ranked or formatted, and it
   is not obliged to agree with anything already planned: working out
   what it collides with is the next step's job, not the owner's. It has
   a plain descriptive name and no priority prefix.
2. **The agent orchestrates, on the owner's word.** Nothing happens to a
   short ticket until the owner asks for it. The agent's job is then not
   to implement the request in code. It is to **make every open ticket
   agree with it**:
   - read every ticket in `openTickets/`, not only the obviously related
     ones;
   - create, split, re-rank, rename or retire tickets as the request
     implies;
   - carry the request into the specifications it changes, because a rule
     that lives only in a ticket is a rule nobody will find;
   - repair every cross-reference the changes break.

   The point of doing it in one pass is consistency. A request answered in
   one ticket and forgotten in six others leaves the pile saying
   different things in different files, and the next reader cannot tell
   which one is current.
3. **The plans carry the work.** Implementation happens against
   `openTickets/`, one ticket at a time, under §2 to §5. By then the
   short ticket has done its job and is closed (§6).

A project's own `DevTickets/README.md`, if it has one, is the fill-in for
this section: where `DevTickets/` sits, the branches the project has and
the prefix each one gives a ticket. It does not restate the loop.

## 7. What this does not cover

Specs (a project's own `AdditionalSpecs.md`, the shared
`DevSpecs.md`, [DOCSTYLE.md](../documentation/DOCSTYLE.md), this file), a
project's own `audit.md`, `README.md`, and the tutorials are
**living documents**, not tickets. They are edited in
place forever, are never ranked or stamped, and never move to `archive/`.
The test is simple: a ticket describes work to be done and stops being
true once it is done; a living document describes how things are and is
kept true.

## 8. Roadmaps — one goal, several developers

A **roadmap** is the coordination plan of one goal that several developers share. It says who holds which ticket,
who waits for whom, and where the plans are synced. It holds no design: each ticket holds its own. It is a living
document until its goal is reached (§7), and it is as private as the tickets it lists (§1.1).

**Where and what.** One file per goal, `DevTickets/Roadmap/<Goal>_Roadmap.md`. It opens with an abstract and a graph
(DOCSTYLE §1). Then come, in this order: the roles, how to read a ticket's name (§2.4), a table of its tickets, the
gates, the files two lanes both touch, the working rules, and the points still open. The table has one row per ticket:
its link, its role, its **status**, what it waits for, what it unblocks, and what the goal needs from it.

**The roles.**

| Role | Holds |
|---|---|
| `ORX` | The sync of the plans towards the goal: writing the roadmap, ticket reviews and ranks, the gates, archiving, and the last ticket, which checks the goal itself. ORX answers every decision that changes a shared rule |
| `DEV1`, `DEV2`, … | A lane of work, each defined in the roadmap by what it holds |

A role is a lane, not a person: one person may hold two roles, but each ticket names one.

**Three states, shown in the graph and in the table.** Every ticket node of the graph, and the *Status* column of the
table, is in one of three states. The table repeats the graph in words, for a reader who cannot see colors.

| Status | Means | Color |
|---|---|---|
| `done` | The ticket is archived | green, `#2E7D32` |
| `ready` | Every ticket it waits for is archived, so it can start now | blue, `#1565C0` |
| `waiting` | Something it waits for is not archived yet | grey, `#E0E0E0` |

```
classDef done fill:#2E7D32,color:#fff,stroke:#111,stroke-width:2px;
classDef ready fill:#1565C0,color:#fff,stroke:#111,stroke-width:2px;
classDef waiting fill:#E0E0E0,color:#222,stroke:#777,stroke-width:1px;
```

The legend sits under the graph, with the date of the state it shows.

**When a roadmap ticket is archived.** Whoever archives it, human or agent, updates the roadmap **in the same
change** that archives the ticket:

- its node turns `done` and its status says so;
- every ticket that waited only for it turns `ready`;
- the gate it reaches is marked, with the date.

ORX does everything else: re-ranks the piles and answers what the new state asks for.

**Before implementing a roadmap ticket**, read its roadmap. Start a ticket only when it is `ready`, or only the steps
its *Waits for* cell names as free. The gates say what must not be touched yet.

**Who edits it.** Only ORX edits a roadmap, apart from the archiving update above. A developer who finds work the
roadmap lacks writes a short ticket (§6), and ORX turns it into a plan and a row.

**When the goal is reached.** When ORX's last ticket is archived, the roadmap is stamped and moved like a ticket:
`DevTickets/archive/<YYYYMMDD>_<Goal>_Roadmap.md`, with its deep copy (§4.1).

A project's own `DevTickets/README.md` says which roadmaps it has, and who holds ORX for each.

