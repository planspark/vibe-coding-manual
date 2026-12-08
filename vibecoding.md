# The vibe coding guide

> How to take advantage of AI-assisted web development tools as a non-technical contributor
> — one stage at a time, in the order things actually arrived.

*Last updated: 2026-12-08 · Companion to [the setup manual](setup.md)*

**Read this as a menu, not a ladder.** Every stage below was useful on its own, often for
months. Nothing here needs the stage after it. Each one got added when a new *want* appeared —
not because the previous setup was broken.

Stage 4 is the big one and lives in its own document: **[the setup manual](setup.md)**.

**But read the section before Stage 1 first.** The specs came before any of the stages did, and
they are the part that would still be worth doing if every tool here disappeared.

---

## Before anything else: this is one path, not *the* path

**This is how I ended up working, not a survey of how anyone should.** Two kinds of gap are worth
naming up front, because a document like this can read as more considered than it was.

**Tools I have not tried properly.** I looked at Bolt very early on and went with Lovable — I do
not remember a rigorous reason, and it may have been gut feel. It has turned out well: they have
improved enormously over the past year and it reads as a reliable development and design partner
rather than a toy. But **I have not seriously used Replit, Codex, or many others**, so
nothing here is a comparison and none of it is a recommendation against anything.

**Capabilities I have not used.** I have barely touched skills — in Lovable or in Claude — and I
have not been feeding Lovable much project context lately: briefings, background, accumulated
knowledge. Not on principle (most of my projects’ context now lives in their respective Obsidian vaults). **Things have worked well enough that the need never got urgent**,
which is a perfectly ordinary reason and also exactly the kind of blind spot worth declaring.

So: take what is useful, and assume the parts I have not explored are not evidence about anything.

---

## The stages at a glance

```mermaid
flowchart LR
  S1["1 · Lovable"] --> S2["2 · GitHub + local repo"] --> S3["3 · Standalone Supabase"]
  S3 --> S4["4 · Vault + Claude Code"] --> S5["5 · Agents on cron"]
  S5 --> S6["6 · Personal assistant"] --> S7["7 · Standards library"] --> S8["8 · Messaging"]
  classDef done fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  classDef pending fill:#f5f5f5,stroke:#bbb,color:#666,stroke-dasharray:4 3
  class S1,S2,S3,S4,S5,S6,S7,S8 done
```

| | Stage | What it unlocks |
|---|---|---|
| 1 | Lovable | shipping real apps without writing code |
| 2 | GitHub + local repo | editing without spending builder credits, and a copy you own |
| 3 | Standalone Supabase | full database access — and the ability to grant an agent write credentials |
| 4 | **Vault + Claude Code** | an architect with the whole context, not just the code |
| 5 | Agents on cron | the database grows itself, overnight |
| 6 | Personal assistant | comparing and deciding across projects |
| 7 | Standards library | write a rule once, adopt it by version |
| 8 | Project→assistant messaging | a defect found in one project gets fixed in all of them |

---

---

# Before any of it: the spec

**→ [Spec-driven development](spec.md)** — its own document, because it is the longest and the
most transferable part of this.

**The short version:** an AI builder may not always tell you your requirements are ambiguous. It picks
a reading and implements it beautifully, and you meet that decision weeks later when the behavior
is load-bearing. **Every ambiguity you leave becomes a decision somebody else made for you.**

So: four questions, a rough draft, a list of everything it exposed, two different adversarial
reviews, a technical design, a simulation — and only then version 1.0. **At least two-thirds of the
work on a project happens before any code exists**.

---

## Stage 1 — Lovable

```mermaid
flowchart LR
  You(["You"]) -->|prompts| L["Lovable"] --> App["Live app"]
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class L,App new
```

**What it unlocks.** You describe what you want and a working, deployed web app appears.
Not a mockup — a real one, with a database behind it and a URL you can send to someone.

For anyone who has had ideas for years and no way to build them, this is the whole ballgame,
and it stays impressive after the novelty wears off.

**How to start.** Describe the app in a few paragraphs, then iterate in the chat. Publish
early — a deployed thing you can show is worth more than a better thing you cannot.

**What it made possible to want.** Two things, both of which point at stage 2:

- **Do it more, and cheaper.** Every message costs credits, including the small ones —
  a typo, a padding change, a copy tweak.
- **Hold a copy of your own code.** Not a criticism of anyone. If a project matters, you want
  its source somewhere you control.

---

## Stage 2 — GitHub and a local repo

```mermaid
flowchart LR
  You(["You"]) -->|prompts| L["Lovable"]
  L <-->|sync| GH["GitHub"]
  GH <-->|clone / push| Local["Local repo"]
  L --> App["Live app"]
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class L,App,You prior
  class GH,Local new
```

**What it unlocks.** Lovable syncs to a GitHub repo; you clone it. Now changes can be made
locally and pushed back, and Lovable picks them up. Small edits stop costing credits, and the
source lives somewhere you own.

**How to set it up.** Connect GitHub from Lovable’s project settings, then clone the repo to
your machine. Read the sync direction carefully once — the builder pushes to the same branch
you do, so **fetch before you start** and expect to resolve the occasional divergence.

**One thing that used to belong here and no longer does.** Until 2026, a builder’s stock output
was a client-rendered single-page app — fine to use, invisible to search engines and link previews,
because the content only existed after JavaScript ran. Migrating off that was real work and several
of my projects paid for it.

**Lovable made server-side rendering the default for new apps on 13 May 2026**, and made existing
ones crawler-readable. If you are starting now, you start where the rest of us ended up. I mention
it because the *lesson* outlived the problem — see
[the spec page](spec.md#why-this-is-worth-the-effort--one-line-of-evidence).

**What it made possible to want.** If the code is on your machine, something on your machine
can read it — which is stage 4.

---

## Stage 3 — A standalone Supabase project

```mermaid
flowchart LR
  L["Lovable"] <-->|sync| GH["GitHub"] <--> Local["Local repo"]
  L --> App["Live app"] --> DB[("Supabase<br/>your account")]
  L -.->|writes schema| DB
  You(["You"]) -.->|writes schema| DB
  Third(["Agents, scripts"]) -->|granted credentials| DB
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class L,GH,Local,App prior
  class DB,Third new
```

**What it unlocks.** The app’s database lives in a Supabase project **in your own account** —
not one your builder manages for you. That means the dashboard, the SQL editor, the CLI, and
most importantly **the ability to issue credentials to something that isn’t you**.

**That last one is the door to stage 5.** When I
started the project that would be maintained by overnight agents, the database was on the
builder’s managed backend — and there was no way to issue those agents write credentials. An
agent that writes to your database needs write access to your database. If you cannot grant
that, you cannot have the agent, and no amount of cleverness elsewhere gets around it.

So the project got a standalone Supabase project instead, in an account I control. The dates
say how quickly: the vault and the first agent on one day, the second agent and the standalone
database the next.

**This is the stage I would most argue for if you only take one.** Everything from stage 5
onward depends on being able to hand a credential to something that isn’t you.

**How to set it up.** Create the Supabase project first, then connect it from the builder.
Note the project reference, and **link the CLI on day one**:

```bash
supabase link --project-ref <your-ref>
supabase migration list --linked
```

Do it while there is nothing to lose. A database you cannot reach from the command line is
fine for a week and a genuine problem six months in, when it holds data you cannot reproduce
and a schema nobody has ever compared against the repo.

> ### ⚠️ The problem you have just signed up for
>
> *An aside, not a step. Skip it until something stops adding up — then come back.*

Two parties could already change the code. Now **three can change the database** — you, the
builder, and later the agents — and nothing reconciles them. This is the largest body of hard-won
practice in my whole setup, so here is its shape.

**SQL reaches a database by several routes, and they leave different traces:**

| Route | What happens | What it leaves |
|---|---|---|
| 1 | the builder writes and applies a migration | a file *and* a ledger row |
| 2 | the builder applies *your* file, stamping its own version | the same change filed twice |
| 3 | somebody pastes into the SQL editor | a schema change **no file describes** |
| 4 | a file that was never applied | code shipping ahead of the schema |
| 5 | you apply your own files deliberately | file and row, matching |

**Route 3 is the one that hurts**, because nothing else in your tooling can see it. **Route 4 is
the one that bites in public**: code deploys, the database does not, and signed-in pages come up
empty while every check reports green.

**No single check covers it.** Each compares a different pair:

| Check | Compares | Catches |
|---|---|---|
| `git fetch`, *then* `git status` | repo vs remote | somebody else edited the files |
| a drift check | repo vs ledger | a file that was never applied |
| `db diff` | repo vs live schema | a change with no file — route 3 |
| rebuild from empty | files vs a fresh database | the files no longer reproduce reality |
| regenerate types | database vs your code | code compiled against a stale schema |

I wrap those into two commands: one at the start of a session, one before every publish.

**Three things learned expensively:**

- **Clean bookkeeping does not mean the recipe works.** One project’s ledger read *20 of 20
  applied* and could not rebuild its database from those files at all.
- **“Could not determine” must never look like “no problem.”** My drift check has three exit codes
  for this: in sync, drifted, and *could not tell.* Collapsing the third into the first turns a
  failure to ask into an answer of no.
- **Where a change’s effect is observable, probe the effect.** Bookkeeping cannot tell you whether
  a permission change actually ran. Calling the thing as an anonymous user and reading the error
  code can.

**What it made possible to want.** An agent close enough to both the code and the database to
do this bookkeeping for you, which is stage 4.

### The stack this ends up as, and why the separation matters

By the time all of this settles, the pieces are deliberately owned by different parties:

| Service | Role |
|---|---|
| **Lovable** | builds and hosts the app |
| **GitHub** | the code — mine |
| **Supabase** | the database, my own project, not the builder’s managed one *(stage 3)* |
| **Resend** | transactional email |

**There is no single vendor here I could not walk away from.** A different builder, self-hosting,
or somebody else taking over development — the code, the data and the email all already belong to
me. That is not a hypothetical benefit; it mattered more than once this year, and Core Requirements
calls it vendor portability for a reason.

---

## Stage 4 — The vault, and Claude Code inside it

```mermaid
flowchart LR
  subgraph V["Project vault"]
    C["CLAUDE.md · memory · sessions · docs"]
    Local["app/ — the code"]
  end
  Claude(["Claude Code"]) --> V
  Claude -.->|edits, you commit| Local
  Claude -.->|reads · writes schema| DB[("Supabase")]
  L["Lovable"] <-->|sync| GH["GitHub"] <--> Local
  L --> App["Live app"] --> DB
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class L,GH,App,DB,Local prior
  class V,C,Claude new
```

**What it unlocks.** The builder only ever sees the code. A vault holds everything it does
not: the product spec, the technical design, the decisions you made and rejected, the research,
the session history. Put Claude Code in that folder and you stop having a coding assistant and
start having something closer to an architect — one that can answer *“why is it like this”*
because the answer is in a file it has read.

**The vault is a plain folder of markdown files, and I work in it through
[Obsidian](https://obsidian.md).** Obsidian is free, it makes the specs, notes and session logs
pleasant to read and to link, and a community plugin puts Claude Code in its sidebar, so the
documents and the agent working on them sit side by side. The folder is the point; Obsidian is
the window onto it, and any editor would do. Setup details are in [the setup manual](setup.md).

**Three things arrive with it**, and they are the reason the stage is worth its own document:

- **Persistence** — memory files and session notes. The difference between a smart session and
  an assistant that knows your project.
- **Authority boundaries** — an explicit table of what it may do without asking. This is what
  makes stages 5 through 8 safe rather than reckless.
- **The vault under version control** — the code was already backed up through GitHub. The
  vault is the part that exists only on your laptop.

**Two builders, both fully onboarded.** This is the part the diagram is trying to show and the
part people miss: the agent in the vault is not a commentator. It reads and edits the code
alongside the builder, and it reaches the database directly — running migrations, or handing you a
command to run in the terminal when something needs your hand on it. Lovable and Claude Code are
both doing development work on the same project, from different angles.

### The part that surprised me most: two AIs that argue

Once this is running you have **two AIs working on the same project from different angles**, and
that turns out to be the most useful property of the whole arrangement.

**They know different things.** The agent in the vault has the wider view — the specs, the
decisions, the history, why things are the way they are. The builder is closer to the stack it
builds on, and knows things about that stack the vault agent does not.

**So I have them talk through me.** A typical pattern: the vault agent writes a long, specific
prompt for the builder — entire migrations outlined, the copy written out, the edge cases named —
and the builder executes it. I also still work directly in the builder’s chat for small things:
*fix this, add that.*

**What makes it work is that neither just complies.** Handed a large prompt, the builder will
often come back and either ask before proceeding, or execute and then report — what it did, what
it did not do, what it decided on its own, and what it wants me to decide first. That last
category is the valuable one.

And it runs the other way just as often. The vault agent regularly says some version of *“you are
right, that is the better approach”* or *“that was an oversight on my end.”* Sometimes it pushes
back instead: *“good point, however — because of X and Y we should do it this way. But let me
improve the thing so it can handle your case.”*

**Neither of them is right all the time, and that is the point.** What they seem genuinely good at
is knowing when they cannot confidently execute something — and saying so. Two of them,
disagreeing in front of you, catch things one of them alone would have implemented beautifully
and wrongly.

**→ [The setup manual](setup.md) is the whole of this stage.**

**What it made possible to want.** Once one project has this, the others visibly do not. And
each vault accumulates its own conventions in isolation — which is stages 6 and 7.

---

## Stage 5 — AI agents on a schedule

```mermaid
flowchart LR
  subgraph V["Project vault"]
    C["charter · memory · sessions"]
    Agents["agents/ — their own charters"]
  end
  Cron(["cron"]) --> Agents -->|write, with provenance| DB[("Supabase")]
  Claude(["Claude Code"]) --> V
  App["Live app"] --> DB
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class V,C,Claude,App,DB prior
  class Agents,Cron new
```

**What it unlocks.** The database grows while you sleep. **The work they do is web search, web
research, and data processing** — find candidate sources, read pages, extract structured facts,
resolve them against what is already there, and write the result.

Agents run locally on a schedule. Nothing is hosted; the laptop has to be on.

The concrete version: one project’s dataset went from a seed to tens of thousands of sourced
records this way, built by two agents with distinct jobs — one that decides what is worth
reading, one that reads it and records every claim it finds.

**How to set it up.** Each agent gets its own charter, the same way you do — what it is, what
it may write, what it must record. Give them narrow, separable jobs; two small agents that
hand off beat one that does everything, because you can tell which one is wrong.

**If the agents write data: provenance from day one.** Every record carries where it came from and
how confident the agent was. Retrofitting that means re-crawling everything. *(This one matters if
your project is a dataset. Skip it if the agents are doing something else.)*

**What it made possible to want.** Unsupervised writes raise a question that does not come up
anywhere else: **who watches the watcher?** A health check that is disabled alongside the thing
it monitors turns silence into a signal that everything is fine. Ask what a failure would
*look* like before you trust a quiet dashboard.

---

## Stage 6 — A personal assistant across projects

```mermaid
flowchart LR
  A(["Personal assistant<br/>its own vault"]) -.->|reads| P1["Project A"]
  A -.->|reads| P2["Project B"]
  A -.->|reads| P3["Project …"]
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class P1,P2,P3 prior
  class A new
```

**What it unlocks.** A vault of its own, with an agent whose job is not one project but *the
portfolio*: compare, evaluate, prepare, decide. It is the thing that can answer “which of these
is furthest along,” “what did we decide about X across all of them,” and “is this a real problem
or did I just meet it twice.”

It also holds the work that belongs to no single project — the writing, the personal site, the
calendar of what is due when.

**How this actually happened, which is not how I would have planned it.** This vault was my
*first* — it predates every project in the portfolio. It started as a personal assistant, got
renamed once it had a personality, and only later did I realize the interesting thing it could do
was look at all the other vaults at once. The supervisor role was a discovery, not a design.

**How to set it up.** Exactly like stage 4, one level up. Its own vault, its own charter, its
own memory. **It reads the projects; the projects do not read each other.** Hub and spoke, and
the spokes stay unaware of one another on purpose.

**What it made possible to want.** The first thing comparison reveals is that the same problem
has been solved a different way in every project, each defensible, none written down. That is stage 7.

---

## Stage 7 — A standards library

```mermaid
flowchart LR
  Std[["standards/<br/>versioned rules"]]
  P1["Project A"] -->|reads, pins a version| Std
  P2["Project B"] --> Std
  P3["Project …"] --> Std
  A(["Personal assistant"]) -->|maintains| Std
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#e8f0fe,stroke:#4a6fa5,color:#1a2b45
  class P1,P2,P3,A prior
  class Std new
```

**What it unlocks.** Write a rule once, in one document, with a version number. Projects
reference it by name and version rather than restating it. When the rule improves, the version
moves and existing references keep pointing at what they were written against — so upgrading is
a deliberate act, project by project, not something that happens to you.

What ends up in it is unglamorous and load-bearing: how a database schema stays honest when
three parties can change it, what a security baseline actually requires, how to review code an
AI wrote, how to write a project charter, what US English means here.

**It holds whole features, too, not only rules.** Almost every project eventually wants a blog,
and a proper one is hours of work: authors and tags, drafts and scheduled posts, an editor, image
storage, access rules, SEO and social previews, an RSS feed. Now it is one spec in the library,
and adding it to a new project takes **minutes instead of hours**: the agent reads the spec,
adapts the few points it marks as project-specific, and hands the builder one prompt. It has gone
into several projects this way, and every one that finds a gap makes it better for the next.

**How to set it up.** Start with the rule you have now explained twice. Give it a version
number and a date. Add the evidence — *which project hit this, and what happened* — because a
standard assembled from taste is one nobody follows, and evidence is what makes a rule
checkable later.

### The mechanics that make it hold together

- **Every document has a version and a changelog line.** Never edit one without at least a patch
  bump — if it was worth editing, it was worth recording. I have broken this myself and had a
  project catch me.
- **A project pins a version *and a date*.** The number alone does not say which text was read,
  and on a day of heavy revision that is the whole question.
- **A patch never changes what conforms.** That contract is what makes a pin worth having: pinned
  at v1.1, you are covered through v1.1.x and owe no re-read. A minor bump means *look*.
- **Applicability is a condition about what is at stake, never a category of project** — *it has a
  database*, *it serves a second language*, *real people can lose something*. A category can only
  be belonged to; a condition can be checked. **This is what lets a one-page site and a nine-table
  app read the same library** without the small one drowning in ceremony. “Does not apply here” is
  conformance, not an exemption.
- **A standard describes a pattern; it never tracks who has adopted it.** Adoption status goes
  stale within days and gets read as current. Keep project state in the project.
- **Anything a project must follow has to live where that project can read it.** A rule filed
  somewhere outside its reach is unfollowable *and* its absence is unreportable. Obvious, and I
  have violated it four times — twice in the week after writing the rule down.

**What earns a place:** a rule when it recurs across projects *and* has a precedent to point at.
Every entry names the incident it came from. A library assembled from taste rather than evidence is
one nobody follows, including its author.

**What it made possible to want.** A library only helps if projects notice it changed. Doing
that by hand across more than ten vaults is exactly the kind of task that gets skipped.

---

## Stage 8 — Project→assistant messaging

```mermaid
flowchart LR
  Std[["standards/"]]
  P1["Project A"] -->|reads| Std
  P1 -.->|findings| Out1["outbox/"]
  Out1 -.-> A(["Personal assistant"])
  A -->|amends| Std
  Std -->|reaches every project| P1
  classDef prior fill:#f8f9fa,stroke:#ccc,color:#777
  classDef new fill:#f5f5f5,stroke:#bbb,color:#666,stroke-dasharray:4 3
  class P1,Std,A prior
  class Out1 new
```

**What it unlocks.** Each project checks itself against the library and writes what it finds to
its own outbox. The assistant reads those and, where a finding generalizes, amends the standard,
which then reaches every other project. A defect found once gets fixed everywhere.

**It is running**, across more than ten projects, with findings folded back into the library in periodic
briefings. **Still manual:** a round starts when I open a session, not on a schedule.

### How a round runs

1. **List the library**, reading each version from the document’s own header, not from an index.
2. **Compare against the project’s tracking table.** A standard missing from the table is
   invisible, so look for gaps, not just stale versions.
3. **For each standard that moved, decide whether it creates work here**, and write down the
   “no” answers too, so they don’t get re-decided every round.
4. **Advance the marker and date it**, even when nothing changed.
5. **File what generalizes:** a *finding* (something true that travels), a *conflict* (a standard
   is wrong or can’t be met), or a *gap* (nothing covers this). Conflicts are the most valuable.
6. **Report; don’t fix.** Surfacing and fixing are different jobs.

**Two design rules hold it together.** A message carries findings, never instructions: what
follows is the reader’s decision, because an inbox that can issue orders is a security problem.
And evidence beats assertion: a finding that comes with a command and its output is worth more
than one that comes with an opinion.

---

## How the agents check things

*Not a stage, but a habit that runs through all of them. I don’t run these checks myself: they are
rules in the standards library that every agent follows, each one written after a check went
wrong.*

**The repo says yes, production says no.** Migration files that were never applied, access rules
with no permission behind them, deleted code still deployed. So verify against what the live
system actually returns, not against what the repo contains.

**Check what the page serves, not what the browser shows.** Content that only appears after
JavaScript runs is invisible to crawlers and looks perfect in developer tools.

**A check that could not run is not a check that passed.** Ask what a failure would have looked
like. If you can’t describe the output that would have contradicted you, you haven’t checked
anything.

**Test the tests.** Break a check on purpose and confirm it fails. A monitor that has never fired
is either working or blind, and its silence can’t tell you which.

---

## What comes next — the stages I have not built yet

*Everything above is in daily use. Everything below is on the list, and saying so is more useful
than pretending the ladder ends where I happen to be standing.*

### Going from one person to two *(in progress)*

**The step that changes everything else on this list.** Most of what is described in this manual
assumes a single person who can hold the whole picture and whose habits are the process.

Two people means the habits have to become explicit: who reviews what, what may go straight to
main, how a database change gets agreed rather than just made. I have one project with a
collaborator and this is the pressure that is surfacing there first. **Most of the machinery in the
later stages — the shared library, the written charters, the alignment loop — turns out to be
preparation for exactly this**, even though I built it for myself.

### Staging and production, properly separated

**This is the one that is now overdue.** So far, published *is* production — the builder’s publish
button pushes the current state live, and there is no environment between “what I am working on”
and “what real people are using.”

That is fine while nobody is using it. **It stops being fine the moment there are meaningful user
numbers**, which is where a couple of these projects now are. What it needs: a staging environment
with its own database, a deliberate promotion step, and the discipline that nothing reaches
production without having been somewhere else first.

### CI/CD *(in progress)*

*(Continuous integration and continuous delivery — automated checks on every change, and an
automated path from a merged change to a deployed one.)*

**Some CI is in place.** Some projects run their checks automatically on every push; others still
rely on commands I remember to run, and “the human remembered” is not a control: it degrades
exactly when things are busiest.

**CD isn’t there yet.** Deploying is still the builder’s publish button. That’s fine for one
person, and it stops being fine with more than one contributor (see above). With one
person a forgotten step is a mistake; with two it is a mistake that lands on somebody else.

### Enforced gates in the pipeline

**Today most of my rules are written down, and almost none are enforced.** A charter says an
agent must ask before it writes to production; nothing stops it if it does not. That works while
one careful person is watching.

**What it needs:** one verify command per project that runs everything that has to pass, and hard
stops, not reminders, on the two things that cannot be undone: a secret in a commit and a write
to the production database.

### Loop-based development, a.k.a. loop engineering

**The biggest change in how the work feels since the vault itself.** Everything in the stages above is, at
heart, a conversation: I ask, the AI answers, I read it, I ask again. I am the loop.

The next step is handing the loop over. Instead of a prompt, the agent gets a goal and **a check
that defines “done”** (the tests pass, the build is clean, the spec’s acceptance criteria hold), and
it iterates on its own: change the code, run the check, read the failure, fix, run it again. I
review the result instead of every step.

**What makes it work is everything earlier in this guide.** A loop is only as good as its
definition of done, which is why the specs and the tests matter more here, not less. It also needs
a budget and a stop condition, and narrow permissions, because an agent that can retry forever will.
And the [checking habit](#how-the-agents-check-things) applies with full force: *a check that could not run
is not a check that passed*, and a loop will happily report green on one.

### Agents that learn from feedback

**The agents make judgment calls, and an editor corrects some of them.** At Justine.news every
story an agent is unsure about goes to a person for a yes or a no. Those decisions are stored,
and so far nothing reads them.

**The step:** feed the editor’s decisions back into the agent’s instructions, so it improves on
the calls it gets wrong, with a person approving each change to those instructions.

### LLM-based evals

**Before changing an agent’s instructions, I want to know whether the change made it better.** An
eval is a fixed set of cases with the right answers, run against the agent before and after.

**Where it starts:** what counts as on topic at Justine.news. A frozen set of articles with the
editor’s verdict, and a report of every case where the agent and the editor disagree. Not built
yet.

### Agent teams for go-to-market

**So far each agent works alone:** it reads its own queue, writes the next one and exits. The
next step is agents that hand work to each other, from finding an organization that might care
to drafting the first message, with a person reading every message before it is sent.

**I have one test bed and no verdict yet.**

### AI via APIs *(in progress)*

Agents that call a model can bill a personal subscription or an API key, and it isn’t always
obvious which, as one surprise on a bill taught me. A subscription also ties the agents to one
person’s login on one machine, which the next item can’t live with.

**So I am gradually moving more of the AI work into the cloud**: API keys metered per call, a cap
on each, and the bill checked against what the agents were supposed to be doing. One project
already calls two providers’ APIs for its moderation queue.

### Agents in the cloud

The agents in [stage 5](#stage-5--ai-agents-on-a-schedule) run on my laptop, so they stop whenever
it sleeps, travels or reboots, and a gap looks exactly like a quiet day. Some things can’t live on
a laptop at all: anything other people’s software calls, such as a feed or a webhook, has to
answer whenever it is asked.

**What it needs:** an always-on place for the scheduled agents to run, their keys in a secrets
store rather than files on disk, a spending cap per run, and an alert when a run fails *or simply
doesn’t happen*.

### MCP *(in progress)*

*(Model Context Protocol: a standard way for an AI assistant to use another application’s tools
and data.)*

**One server is live.** Justine.news answers at `justine.news/mcp`: a reader connects their own
assistant and asks the archive in plain language. The assistant searches the stories or fetches
a digest, and links back to the original articles. It is read-only, has three tools, and returns
nothing a signed-out visitor cannot already see. It took an afternoon, and it is written in the
site’s own code, where it can be tested.

**The work was in the “never” list:** what no tool may return, each line with a test that proves
it. Writing that list also turned up a bug nobody had gone looking for: readers who signed in
could no longer see the public pages.

**Which app is next is not decided.** Tools that change something in an app, not just read from
it, are a different matter: sign-in, narrow permissions and a longer review.

### Use of open models *(in progress)*

I have barely started here — a week or two of poking at it. Most likely it starts on my own
machine and maybe moves to the cloud later. The reports are good and improving
fast, and the appeal is obvious: cost, privacy, and not being dependent on somebody else’s
availability for routine work.

**I have nothing useful to report yet.** Listed because it is clearly next, not because I have an
opinion worth having.

### Social sign-in *(in progress)*

**Signing in with an account people already have.** Sign in with Bluesky is live in beta at
Justine.news, where most readers already have that account. Google and Facebook are next.

### A trust page on every app *(in progress)*

**A public page that says where the app stands against the security and privacy standards a
reader will look for.** No badges and no “compliant”: those belong to paid audits I have not had.
The pattern is the one the accessibility statement already uses: what is claimed, the evidence,
and the known gaps.

**Status:** the standard is written, the first page is due by the end of December, and none has
shipped yet.

### Payments

**None of the apps charges anything yet.** Checkout and paid plans come with the first app that
is ready for them, and with them a list of things I have not had to think about so far: refunds,
receipts, tax, and what happens to an account when a card fails.

### Open source

**Releasing data and code, and contributing to other projects.** The engine behind Justine.news
is meant to become a repository of its own, so that others can run a newsroom on a topic of their
own. License and home are not decided.

### Hosting it myself

Instead of publishing through the builder, running the apps in an environment I control.

**Not urgent** — and worth being honest that the current arrangement works well. But the whole
argument in [stage 3](#stage-3--a-standalone-supabase-project) is about not depending on a single
vendor, and hosting is the last piece still sitting on the other side of that line.

---

## What this does not solve

- **It is not free.** A Claude subscription is the floor, and the builder charges on top.
- **It does not make you an engineer.** It makes the parts that were previously impossible
  merely hard, and moves the bottleneck to knowing what to ask for.

---

*A living document. The date at the top is the one that matters. Corrections welcome.*
