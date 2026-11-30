# Feature kickoff brief: <feature name>

- Feature lead: <name>
- Date: YYYY-MM-DD
- Status: Draft | Signed off by <names> | In progress | Done
- Sign-off needed from: PM, backend, design, QA, <other platform>

Two pages is the limit. If something is unknown, write 'unknown', give it an owner and a date.

## 1. Outcome and user problem
_Who has what problem today, and what will be true when this ships? One sentence each. Add one signal you can observe (a metric, a support-ticket count, a task time)._

...

Ask: PM: How will we know it worked? What result would make you stop or change this?

## 2. Scope and non-goals
_In scope: the behaviors you will build. Not in scope: at least two things a reasonable person would assume are included. Mark each assumption with (A)._

In scope:
- ...

Not in scope:
- ...
- ... (add at least two)

Ask: PM and design: What would you expect to see that I have not listed?

## 3. Dependencies and owners
_Everything you need from someone else, with a name, a date and a status (Not started, In progress, Done, Late). You update the status at every check-in._

| Dependency | Owner | Needed by | Status |
|---|---|---|---|
| | | | |
| | | | |

Ask: Backend: Is the API contract written down? What are the error cases, limits and versioning rules? When can I call a real endpoint? Design: Which states are not designed yet (empty, error, loading, offline)?

## 4. Mobile constraints
_Answer each line with a sentence or 'not applicable, because ...'._

- Minimum app version and old clients: what do app versions already in the field do with the new backend behavior?
  - Answer: ...
- Feature flag and rollout: who controls the flag, what is the rollout plan, how is it turned off (kill switch)?
  - Answer: ...
- Offline and failure states: what does the user see with no connection, a slow one, or a server error?
  - Answer: ...
- Release train: which release carries this, when is the code freeze, how much time for store review?
  - Answer: ...
- Permissions and privacy: any new permission, personal data or consent text?
  - Answer: ...
- Accessibility, localization and analytics: new strings, screen reader behavior, text scaling; which events, and who confirms they arrive.
  - Answer: ...

Ask: QA: Which OS and device range must pass? What test data and accounts do you need? Backend: Will any response change break old app versions?

## 5. Top risks
_Three at most. A risk without a trigger is a worry. Write what you would see if it were happening. Status: Not seen, Watching, Happening, Closed._

| Risk | Trigger (what you would see) | Mitigation | Owner | Status |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Ask: Team: What is the part of this you least understand? What did we get wrong last time on something similar?

## 6. First demoable slice and milestones
_The smallest path through UI, logic and data (real or stubbed) that you can show the PM, ideally within two weeks. Then the milestones after it. Milestone status: Not started, On track, Late, Done._

First slice: ...

| Milestone | When | Demoable? | Status |
|---|---|---|---|
| | | | |
| | | | |

Ask: PM: Would you rather see a thin version early, or a complete one later? Design: Is the first slice enough to judge the interaction?

## 7. Open decisions
_Questions that block or shape the work. Each has an owner, a date, and a default that applies if nobody decides. When settled, write the date and the answer under Decided._

| Question | Owner | Decide by | Default if undecided | Decided (date, answer) |
|---|---|---|---|---|
| | | | | |
| | | | | |

Ask: Everyone: Which of these will we regret leaving open until the build is half done?

## 8. Definition of done
_Tick what applies and delete the rest. Add anything specific to this feature._

- [ ] Behind a flag; kill switch tested.
- [ ] Old app versions checked against the new backend behavior.
- [ ] Loading, empty, error and offline states built and reviewed.
- [ ] Analytics events verified on a real build.
- [ ] Accessibility check done (screen reader, text scaling).
- [ ] Rollout plan agreed; who watches which signal after release.
- [ ] Notes for support and for the next developer on this code.

Ask: QA and PM: Is there anything you would check before saying yes that is not on this list?

## Check-in log
One dated line per check-in. Statuses: dependencies Not started / In progress / Done / Late; risks Not seen / Watching / Happening / Closed; milestones Not started / On track / Late / Done.

| Date | What changed | What I did | Who I told |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Sign-off
Each owner confirms their own rows, not that the plan is perfect.

- [ ] PM
- [ ] Backend
- [ ] Design
- [ ] QA
- [ ] Other platform
