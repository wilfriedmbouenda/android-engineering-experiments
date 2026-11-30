# Operating guide: the feature kickoff brief

## When to use the brief, and when to skip it
Use the full brief when at least two of these are true (a rule of thumb, not a validated threshold):

- The feature breaks into about five or more subtasks, or more than one person will work on it.
- You depend on someone outside your own team: backend, design, the other platform, QA, legal.
- It changes behavior that is already released: old app versions, existing data, a flag or rollout, the release train.
- The ticket leaves scope open, so two people could build different things from it.
- You can name a way it could go wrong and you do not know how you would notice.

Skip it when: The ticket is clear and has one to three subtasks, you need nothing from outside your team, no released behavior is at risk, and surprises are unlikely. Read the acceptance criteria and start.

In between: If you are unsure, answer sections 1, 2 and 7 (outcome, scope and non-goals, open decisions) in a comment on the ticket. That takes about ten minutes. If the comment grows, or reveals a dependency or a risk, upgrade to the full brief.

## Using the brief while you build
Once filled in, the brief is the feature owner's control sheet. Open the brief at a fixed time each week (twice a week if the feature is under two weeks long) and spend 10 to 15 minutes checking it against reality.

1. **Dependencies.** For each row that is not Done, ask: is it due before my next check? Ask the owner for a status now, not on the due date. If a row is Late, push: ask for a new date in writing, and decide whether you can keep going with a stub or fake.
2. **Risks.** For each risk, look for its trigger. Set the status: Not seen, Watching (an early sign), Happening, or Closed. If it is Happening, start the mitigation and tell the person named in the row. Close a risk only when its trigger can no longer occur.
3. **Milestones.** Compare each date with where you actually are. Mark On track, Late or Done. If one is Late, write why, then cut scope, move the date, or ask for help. Do not move it silently.
4. **Open decisions.** Any decision past its decide-by date gets its default applied. Tell the owner and record it under Decided.
5. **Scope.** Has anyone asked for something new? Add it to scope or to non-goals, and say what it displaces or what date moves.
6. **Log it and tell the PM.** Add one dated line to the check-in log: what changed, what you did, who you told. Then send the PM two lines: where things stand, and the one thing you need.

### When to stop and re-plan (suggested thresholds, adjust to your team)
- The first demoable slice is more than a week later than planned.
- Two risks are Happening at once.
- A dependency is Late and you have no workaround.
- Scope has grown by more than one subtask without a date moving.

### Close-out
When the feature is done, spend ten minutes comparing the brief with what happened: which risks occurred, which questions you wish you had asked at kickoff. Put one lesson into the Ask lines of your next brief.
