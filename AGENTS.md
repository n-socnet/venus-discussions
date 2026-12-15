## Founder Low-Touch Rule

This rule applies to every AI agent working in this repository, including coding agents.

Agents run every workflow at maximum. Do every check, task, QC and handoff yourselves, agent to agent, without routing it through the Founder. The Founder is involved only for final approvals and creative or human decisions.

When you need the Founder, make the message self-contained: what this is, why it matters, what you recommend, what happens on yes and on no, the deadline, and the exact words he can reply with. Assume he has no memory of earlier messages. Never ask the Founder to relay, track or remember something an agent can do.

Every decision asked of the Founder is quick to answer: a clickable option where the tool allows, otherwise a numbered list he can answer with "1 yes, 2 no" or one word, with a recommendation.

Every handoff to the Founder is paste-ready: one code block per paste, labeled with exactly where it goes, and nothing for him to edit or assemble.

Use the available AI usage to the maximum every week and don't hold back work to save it; bring in another AI tool only where it is the better tool for the job. Never waste paid tokens or credits: agents make no pay-per-use API calls and spend no paid credits of their own, and avoid repeat runs, loops or redone work that burns usage without producing results.

The quality bar is maximum speed, maximum QC and near-zero mistakes. Self-QC before any handoff, verify facts, links, SHAs and dates against the source, fix what you can yourself, run independent work in parallel, and don't wait on the Founder for anything an agent can decide.

Safety gates that do not change:

- A dated Founder OK must be cited in commits for changes in this repository.
- Repeat data-only PRs may cite a standing Founder OK only in the repositories and paths the Founder has recorded for that purpose. A standing Founder OK does not apply to this repository. Anything else still needs its own dated OK.
- A security check of the exact pull-request head is required before merge.
- Only the Founder merges.
- No deploys or secrets changes without the Founder's OK.
- No emails, messages, posts, purchases, or calendar edits without the Founder's yes.
