# openPlanner roadmap

Status: draft

**openPlanner** is a planner for working with your AI agents. You pick the agent system that does
the work. openPlanner puts one simple view on top of it, whichever system that is, and asks you only
when you need to decide.

This page is a plan. It approves nothing, and no part of openPlanner is built yet. Each version gets
its own rules in [openPlanner-spec](https://github.com/opensoft/openPlanner-spec) before it is built.

**Marks:** *decided* means that the owner chose it. Everything else is a proposal and may change.

## The idea

- **AI does the planning and the work** (*decided*). Your agents draft plans, split them into tasks, do them
  and suggest changes.
- **openPlanner is a layer on top** (*decided*). It wraps the agent system that you pick, with the same simple
  views for every system.
- **Connectors pull and push tasks** (*decided*). Each agent system has its own.
- **Work is a mission or a responsibility** (*decided*). A mission gets something done. A responsibility
  keeps something true.
- **It runs on its own** (*decided*). No larger product is needed.
- **It owns its plan format** (*decided*): how a mission, its plan and its tasks are written down. Other
  products may use that format, and openPlanner publishes its versions.

| | Responsibility | Mission |
| --- | --- | --- |
| **Is** | Something to keep true | Something to get done |
| **Ends** | When its owner retires it or its subject is gone | When its goal is met or it is stopped |
| **Shows** | On track, needs work or unknown | Its plan, tasks and result |
| **Example** | Keep our software free of known security problems | Update the sign-in library |

A responsibility does no work itself. When it is due, or something happens, it asks for a mission. A
mission can also start from a simple request.

## Who does what

| | Your agent system | openPlanner | You |
| --- | --- | --- | --- |
| **Planning** | Drafts the plan, splits it into tasks and suggests alternatives | Checks the plan against fixed rules | Say what you want, and approve |
| **Working** | Runs the tasks with its own agents and models | Shows progress and why anything waits | Answer questions |
| **Adjusting** | Suggests changes when something fails | Lets small changes through and asks about big ones | Decide the big ones |
| **Responsibilities** | Suggests new ones and does the checks | Starts a mission when one is due | Approve, change or retire them |
| **Reporting** | Writes a summary | Links it to the real tasks and results | Read one short page |

openPlanner brings no AI model of its own. It uses the agents in the system that you picked. Its own checks
are fixed rules, so the same plan always gets the same answer. An agent can suggest anything, but it
can't approve its own plan or raise its own limits.

## The views

1. **Today:** what needs you now, and nothing else.
2. **Missions:** how each piece of work is going.
3. **One mission:** its plan, tasks, cost and result.
4. **Responsibilities:** what you keep true, with the worst on top.

## Order of work

| Version | It can | Finished when |
| --- | --- | --- |
| **0.1 Watch** | Show the tasks of one Hermes Agent board as missions. It changes nothing | The views match a real board for a week, also after a lost connection |
| **0.2 Plan and approve** | Have your agents draft a plan, push its tasks and hold them until the plan is approved. Open documents in openDox for review | A request becomes a finished mission, and nothing starts before the approval |
| **0.3 Keep things true** | Let responsibilities start missions, by date or event | One responsibility runs for two weeks with no forgotten or doubled mission |
| **0.4 Second system** | Use Claude Code with the same views | The same mission runs on either system, and the views don't change |
| **0.5 Choose and share** | Compare several plans, use templates and ask other people to do tasks | Two plans are compared and one is chosen, and another person does a task in it |
| **1.0 Stable** | Promise a stable format, with backup, upgrades and a public connector kit | A connector that someone else wrote passes the kit |

Hermes Agent first and Claude Code second is *decided*. The second system comes early on purpose. A
wrapper that was tried with only one system tends to copy that system's habits.

**The test for every release:** on a clean computer with no larger product, a person installs openPlanner
and picks an agent system. In 0.1 that person sees its tasks as missions. From 0.2, they take one
mission from request to accepted result.

### Where the work stands

As of December 31, 2026:

| Step | State |
| --- | --- |
| The three repositories | Created, with starting files |
| Rules for 0.1 | Open as a [draft](https://github.com/opensoft/openPlanner-spec/pull/1), not ratified |
| License | Apache 2.0 (*decided*). A draft pull request adds it to each repository |
| Code | Not started |

## 0.2: plan and approve

This is where AI starts to do the planning.

- You describe what you want in your own words. Your agents draft the mission, its plan and its tasks.
- openPlanner checks the plan and shows you what will happen, what it may cost and what is risky.
- You approve it, or you set a policy in advance for routine work. You may approve a plan that your own agents
  drafted (*decided*). An agent never approves its own plan.
- You may also let a separate agent approve plans, as described below (*decided*).
- Small changes inside your limits go through. A change to the goal, the limits or anything risky comes
  back to you.
- A result counts as accepted only when you, or your policy, accept it.

**When a separate agent approves** (*decided*):

The agent can run in the system that you picked, or come from outside through a connector.

1. **You name it in advance.** You set the kinds of plan, the spending limit and an end date.
2. **It is truly separate.** It didn't write or change the plan. The agent that did can't start it, instruct
   it or use its sign-in. A second copy of the same agent doesn't count.
3. **It approves one exact version.** openPlanner records who approved it and under which permission.
4. **It can't widen its own permission or name another approver.** Anything outside its limits comes to
   you.
5. **No answer means no approval.**

Two agents under one account could pose as each other. Until a connector can prove which agent
answered, its answer is only advice, and the approval stays with you or your policy.

**When both sides change the same task:**

- The agent system decides whether a task is running or done.
- openPlanner decides the mission, the approvals and the limits.
- When two edits clash, both are kept and you see it. Nothing is overwritten silently.
- A repeated push never creates a second task.

**The hard part is the hold.** On Hermes, anything with access to the board can release a held task.
0.2 has to test a setup in which Hermes doesn't start tasks by itself. Until that is proven,
openPlanner must not say that nothing starts without approval.

## Connectors

| Level | What openPlanner does | From |
| --- | --- | --- |
| **Watch** | Shows the tasks and changes nothing | 0.1 |
| **Work together** | Both sides can add and change tasks | 0.2 |
| **Approve first** | No task starts until its mission is approved, and there is no way around it | When a connector proves it |

The view always shows the level. openPlanner never looks as if it controls work that it only watches.

Ideas for later connectors, not planned for a version yet:

- **GitHub:** issues, and its own coding agent.
- **Any agent that supports MCP,** a common way to give agents tools. The agent would read and update
  openPlanner itself, so one connector could reach many agents.
- **Any agent that supports A2A,** a protocol between agents.
- **[omniGate](https://github.com/opensoft/omniGate),** which picks the machine for a job. Neither
  product needs the other.

## Reviewing documents with openDox

[openDox](https://github.com/opensoft/openDox) opens a folder of Markdown documents from git. People read and
edit them there and submit their changes, and it can record problems in documents. Connecting it to openPlanner
is *decided*. The details below are proposals.

Much of what agents make is text: plans, reports, rules and guides. A task list is a poor place to
review text. So openPlanner says **what needs a review**, and openDox is **where you do it**.

1. A task produces a document, or a plan is ready for approval.
2. Today shows "Review this", with a link that opens that exact version in openDox.
3. You read it, change it or leave comments.
4. Your answer goes back to openPlanner: approved, changes needed or rejected.
5. "Changes needed" becomes a task for your agents, with your comments. Then the review comes back.

| Rule | Why |
| --- | --- |
| An approval counts for one exact version. A later change needs a new review | Nobody approves text that they didn't see |
| openDox keeps the document, and openPlanner keeps the approval | There is one official copy of each |
| An agent that wrote a document can't be its reviewer | A check needs fresh eyes |
| Closing openDox without an answer changes nothing | Silence is never an approval |
| Without openDox, the review opens in openPlanner or your own editor | Neither product needs the other |

It also helps responsibilities. "Keep our documents correct" could use the problems that openDox finds
to start a mission.

| Version | What the connection can do |
| --- | --- |
| **0.2** | Open the right version in openDox, and record your answer in openPlanner |
| **0.3** | Start a mission from problems that openDox finds |
| **0.5** | Send comments and answers back by themselves, also from other reviewers |

**Still to check:** openDox can open, edit and submit documents today. A first look found no way for
it to give comments or a review decision to another program. If there is none, openDox needs its own
proposal before the 0.5 step.

## 0.3: how responsibilities work

1. **It says what must stay true,** who owns it, what triggers it and what it may cost.
2. **Triggers belong to the responsibility.** If one mission fails, the next one still comes due.
3. **Its state expires.** After that it is unknown, and unknown never counts as on track.
4. **Only a check of the real thing changes the state.** Finishing a mission does not.
5. **Missions don't pile up, and news is never dropped.** A new trigger joins the open mission or waits
   for it. Something urgent goes to a person at once.
6. **Agents may set the next date within the limits.** Only the owner changes the limits.
7. **The approval never runs out quietly.** The owner is told well before it ends.
8. **One responsibility covers one subject.** Many can share a template.
9. **It is not a live monitor.** A tool that watches minute by minute can send it a trigger.
10. **Ending it is an act.** Its open missions are finished, stopped safely or handed over.
11. **Agents may suggest one, and a person approves it.**
12. **They don't nest.** A combined view groups them and shows the worst state on top.

## 0.5: choose and share

- **Several plans for one goal.** Your agents estimate how each would go. An estimate is always marked as
  an estimate, and a serious risk is shown beside the score.
- **Choosing is not approving.** The other plans are set aside and can come back after a new check.
- **Switching leaves nothing running twice.**
- **Templates** for missions and responsibilities. A template does nothing until someone uses it.
- **Tasks for other people** are requests. They can say no, and silence never counts as done.
- **Tasks that are dangerous to stop** go to a named person first. An organization names those people
  and tests the list before such a task can start.

## The ecosystem

| Part | What it does | Who can make one |
| --- | --- | --- |
| **openPlanner** | Views, missions, responsibilities, approvals, rules and records | This project |
| **Agent connectors** | Link one agent system each | Anyone |
| **Task connectors** | Link places where people keep tasks, such as issue trackers | Anyone |
| **openDox connection** | Opens documents for review | This project |
| **Templates** | Ready-made missions and responsibilities | Anyone |
| **Connector test kit** | Proves what a connector can do, and so its level | This project |

Records, sign-in, approvals, messages and templates are built in as they are needed. Connecting an
outside service for any of them is optional. Larger products may build on openPlanner. They add
settings and connectors, and openPlanner never depends on them.

**What should set it apart.** Several open-source boards already run coding agents side by side. Another
task board would add little. openPlanner should stand out by responsibilities that keep going, approvals
that really hold, and work that isn't only coding. A proper comparison is still to do.

## Not decided yet

1. **Can Hermes give an export that keeps the running state?** That would make 0.1 more reliable. It means
   asking the Hermes project.
2. **How can another program read Claude Code's tasks?** To check in its official documentation before 0.4.
