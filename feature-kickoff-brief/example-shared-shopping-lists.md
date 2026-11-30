# Feature kickoff brief: Shared shopping lists

> Illustrative example for a fictional app. Not a real project, and every name and number is made up.

- App: Pantry (fictional recipe app)
- Feature lead: Dana (feature lead)
- Date: 2026-06-02
- Status: Draft

## 1. Outcome and user problem
Today a shopping list lives on one phone, so two people shopping for one household copy lists through messages. When this ships, a user can invite one household member to the same list, and both see added, checked and removed items within a few seconds on a normal connection. Signal: share of users who create a list that has two or more editors within eight weeks (target to set with the PM; 10% is a placeholder).

## 2. Scope and non-goals
In scope:
- Invite one person by link; up to the editor limit set in Open decisions.
- Add, check and remove items; changes appear on every editor's device.
- Each checked item shows who checked it.
- Edits made offline sync when the connection returns.

Not in scope:
- Live presence or typing indicators.
- Comments on items.
- Sharing recipes (only the list is shared).
- Conflict merging smarter than last change wins per item (A: acceptable for v1).

## 3. Dependencies and owners
| Dependency | Owner | Needed by | Status |
|---|---|---|---|
| Shared-list endpoints and invite links | Backend team | Week 2 | Contract draft written |
| Designs for invite, accept, removed-from-list, sync error | Design | Week 1 | Invite designed; error states missing |
| Same invite link must open the right app on iOS | iOS team | Week 3 | Not started |
| Two-device test plan and test accounts | QA | Week 3 | Not started |
| Analytics events for invite, accept, edit | Data | Week 4 | Not started |

## 4. Mobile constraints
- Old clients: versions before this release cannot open shared lists. The backend keeps returning the single-user list shape for them. An invite link opened on an old version shows an upgrade prompt.
- Flag and rollout: server-controlled flag 'shared_lists'. Internal first, then 5%, 25%, 100%. Turning the flag off hides the Share button; existing lists keep working.
- Offline and failure: edits queue on the device and sync on reconnect, with a 'not synced' marker per item. A rejected sync shows a retry, not a silent drop.
- Release train: ships in the next monthly release. Code freeze and store review time to confirm with the release manager.
- Permissions and privacy: no new permission (uses the system share sheet). Names of editors are visible to each other: check wording with the PM.
- Accessibility, localization and analytics: the checked state and 'not synced' marker are announced by the screen reader; about 12 new strings; events invite_sent, invite_accepted, item_edited, confirmed by Data on an internal build.

## 5. Top risks
| Risk | Trigger | Mitigation | Owner | Status |
|---|---|---|---|---|
| Two people edit the same item offline and one change is lost | Two-device test shows a missing or duplicated item after reconnect | Per-item timestamp, last change wins, show 'updated by'. Test offline on both devices before the internal rollout. | Dana | Not seen |
| Backend contract is late | No callable endpoint by the end of week 2 | Build against an interface with a fake implementation; demo the first slice on the fake. | Dana and backend lead | Not seen |
| An invite link is forwarded to someone else | A list has editors nobody recognizes | Links expire; the list owner can see and remove editors. | Backend | Not seen |

## 6. First demoable slice and milestones
First slice: Two emulators share one list through a fake backend: create invite, accept on the second device, add an item on one, and it appears on the other. No offline handling, no polish.

| Milestone | When | Demoable? | Status |
|---|---|---|---|
| Contract agreed with backend | Week 1 | No | Not started |
| First slice on the fake backend | Week 2 | Yes | Not started |
| Real backend, offline queue | Week 4 | Yes | Not started |
| Internal rollout behind the flag | Week 5 | Yes | Not started |
| 5% rollout, then widen | Week 6 | Yes | Not started |

## 7. Open decisions
| Question | Owner | Decide by | Default if undecided | Decided |
|---|---|---|---|---|
| Maximum editors per list | PM | End of week 1 | 5 | Open |
| Can editors remove each other's items? | PM and design | End of week 1 | Yes | Open |
| Invite link lifetime | Backend | End of week 2 | 7 days | Open |
| Notify editors of changes? | PM | Before week 5 | No notifications in v1 | Open |

## 8. Definition of done
- [ ] Behind a flag; kill switch tested.
- [ ] Old app versions checked against the new backend behavior.
- [ ] Loading, empty, error and offline states built and reviewed.
- [ ] Analytics events verified on a real build.
- [ ] Accessibility check done (screen reader, text scaling).
- [ ] Rollout plan agreed; who watches which signal after release.
- [ ] Notes for support and for the next developer on this code.

## Check-in log (illustrative)
| Date | What changed | What I did | Who I told |
|---|---|---|---|
| Week 2 | Backend contract is not agreed and there is no callable endpoint. Milestone 1 is Late. Risk 'Backend contract is late' is Happening. First slice still On track. | Built on the fake implementation behind the interface. Asked the backend lead for a date in writing: Thursday. | Backend lead; PM (two lines) |
| Week 3 | Contract delivered Thursday, so that risk is Closed. The iOS invite-link row is due this week and still Not started. 'Maximum editors' is past its decide-by date. | Asked the iOS lead for a status and booked 30 minutes on link handling. Applied the default (5) and recorded it. | iOS lead; PM |
