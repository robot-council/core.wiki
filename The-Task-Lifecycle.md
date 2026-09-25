Describes robot-council/core v0.6.15.

A task is one unit of work in the fleet's queue. It moves through seven statuses by eight transitions, and every transition is one conditional database write: the statuses it may start from, the holder it requires, and the claim eligibility rule are all in the write's `where`, so two agents racing for one task are settled by the database, not by whoever read first ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php), [#25](https://github.com/robot-council/core/issues/25)). Which session holds which ability is covered in [[Roles]].

## Statuses

| Status | Meaning | Held by a session | Terminal |
| --- | --- | --- | --- |
| `pending` | Waiting to be claimed | no | no |
| `claimed` | Held by one session, which has not started work | yes | no |
| `in_progress` | Being worked by the session that holds it | yes | no |
| `blocked` | Held, and waiting on something outside the session's control | yes | no |
| `done` | Finished successfully | no | yes |
| `failed` | Finished unsuccessfully | no | yes |
| `cancelled` | Called off by a coordinator | no | yes |

Nothing leaves a terminal status ([`TaskStatus.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskStatus.php)).

## Transitions

Call a transition with the MCP tool `task_<transition>` or with `POST {prefix}/api/tasks/{task}/{transition}`. An unknown transition name is a 404 from the router ([`routes/api.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/api.php), [`TaskTransitionTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/TaskTransitionTool.php)).

| Transition | Starts from | Ends in | Ability | Who may do it | Event |
| --- | --- | --- | --- | --- | --- |
| `claim` | `pending` | `claimed` | `tasks:claim` | Any session eligible under #16 (below) | `task.claimed` |
| `start` | `claimed`, `blocked` | `in_progress` | `tasks:claim` | The holder | `task.started` |
| `block` | `claimed`, `in_progress` | `blocked` | `tasks:claim` | The holder | `task.blocked` |
| `complete` | `claimed`, `in_progress` | `done` | `tasks:claim` | The holder | `task.completed` |
| `fail` | `claimed`, `in_progress`, `blocked` | `failed` | `tasks:claim` | The holder | `task.failed` |
| `release` | `claimed`, `in_progress`, `blocked` | `pending` | `tasks:claim`, or `coordinator:direct` | The holder, or any coordinator | `task.released` |
| `reassign` | `pending`, `claimed`, `in_progress`, `blocked` | `claimed` | `coordinator:direct` | A coordinator | `task.reassigned`, plus a `placement.instruction` and a `directive` |
| `cancel` | `pending`, `claimed`, `in_progress`, `blocked` | `cancelled` | `coordinator:direct` | A coordinator | `task.cancelled` |

Source: [`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php). The ability is checked in the controller rather than on the route, because `release` has two ways in ([`TransitionTaskController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/TransitionTaskController.php)).

- **Of the holder's transitions, a coordinator may only `release` a task it does not hold.** It cannot `start`, `block`, `complete` or `fail` one on another session's behalf. `reassign` and `cancel` are the coordinator's own transitions and need no hold ([`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php)).
- **`start` takes an optional `branch`.** Omitting it leaves any recorded branch alone, so resuming a blocked task keeps its branch ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **`complete` and `fail` take an optional `result` object**, bounded in size. No other transition records one ([`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php), [`TransitionTaskController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/TransitionTaskController.php)).
- **Anything that returns a task to `pending` wipes it clean.** The holder, claim time, placement record, hand-back flag, and branch are all cleared ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **The event body is `Task #N <verb>.`** Its `meta` holds `task_id` and `to`, plus `assigned_to` on `claim` and `reassign` ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).

### Answers

| HTTP | Meaning |
| --- | --- |
| 200 | Applied. The body is `{task_id, status, applied: true}`, plus `warnings` on a `reassign`. |
| 403 | The task is in a status this transition starts from, but this session may not do it: you lack the ability the transition needs, you don't hold it, or it fails the #16 eligibility rule. |
| 404 | No such task. |
| 409 | The task is not in a status this transition starts from. This includes the case where somebody else moved it first. Read it again before retrying. |
| 422 | Invalid input, or a placement refused by an invariant (see [Placement](#placement-reassign)). |

Source: [`Outcome.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Outcome.php), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php). The MCP tools return every refusal as an error result rather than a structured success ([`TaskTransitionTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/TaskTransitionTool.php)).

## Who may claim a task (#16)

A session may claim a task only if one of these is true ([#16](https://github.com/robot-council/core/issues/16), [`Task.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/Task.php)):

- the task belongs to the session's own developer, or
- the task was created by a session that held `coordinator:direct` at the time.

The owning developer is copied from the creating session, never taken from the request. Whether the creator was a coordinator is recorded when the task is created, so revoking that ability later does not narrow who may claim the task ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).

Every agent sees that every task exists. A task's title, description, payload, result, issue, and branch are shown only to a session that could claim it, or that holds `coordinator:direct`. Everyone else sees the row with those fields `null` and `readable: false` ([`TaskList.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/TaskList.php)).

## Placement (`reassign`)

A placement is a coordinator handing a task to a named lane, which is a session. It is the `reassign` transition, and it can start from `pending` as well as from any held status, so a coordinator can place unclaimed work as well as move held work ([#316](https://github.com/robot-council/core/issues/316), [`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php)).

### Arguments

| Argument | Required | Meaning |
| --- | --- | --- |
| `session_id` | yes | The lane to hand the task to. It must still exist and not be `gone`. A `stale` lane is accepted. |
| `directive` | yes | Your instructions to the lane, up to the event body limit. |
| `expect` | no | The status you read the task in. It must be one `reassign` starts from. Pass `pending` when placing unclaimed work. |
| `hand_back` | no | `true` when you are returning a gate's pull request to the lane that made it, rather than placing new work. |

Sources: [`TransitionTaskController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/TransitionTaskController.php), [`TaskTransitionTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/TaskTransitionTool.php), [`TaskList.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/TaskList.php).

- **A directive is required.** A placement without one is refused, whether it arrives through the endpoint or through a direct call to the store. A lane holding work nobody told it about was the failure #316 removed ([#316](https://github.com/robot-council/core/issues/316), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **`expect` is checked in the write itself.** If a lane claimed the task after you read it as `pending`, the placement answers 409 and takes nothing from that lane. Only `reassign` accepts `expect`. Any other transition refuses it with a 422 ([#328](https://github.com/robot-council/core/issues/328), [#340](https://github.com/robot-council/core/pull/340), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **The lane must pass #16's rule**, exactly as if it were claiming the task itself. If it fails, the answer is 403 ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **The lane is re-read under a lock.** A lane that went `gone` between validation and the write gets a 409 ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).
- **The task records how it came to be held.** A placement stores `placed_by: coordinator` and the `hand_back` flag, and clears the branch. A lane's own `claim` stores `placed_by: lane` ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)).

### Invariants: refused, waived, or warned (#320)

A placement is checked against six hard rules. The rules are assessed before the write and enforced after it, inside the placement's transaction. If any broken rule is not covered by a waiver, the placement is rolled back and the answer is a 422 whose `refused` array lists every uncovered rule as `{rule, reason}`, not just the first. A placement that loses its race (a 409 or 403 from the write itself) reports no refusals ([#320](https://github.com/robot-council/core/issues/320), [#345](https://github.com/robot-council/core/pull/345), [`PlacementRules.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/PlacementRules.php), [`PlacementRule.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/PlacementRule.php)).

| Rule | Refused when |
| --- | --- |
| `ticket_open` | The task names an issue that is closed, or that the fleet has no record of |
| `lane_in_repository` | The task names an issue and the lane's `repository` is not that issue's repository (compared without case) |
| `lane_free` | The lane already holds another task |
| `lane_not_parked` | The lane's seat is parked |
| `ticket_unblocked` | The issue has a `blocked_by` edge whose blocker is open or unknown |
| `assignment_hours` | The placement is new work and it is outside the lane's developer's assignment hours |

- **Three rules apply only to a task that names an issue:** `ticket_open`, `lane_in_repository`, and `ticket_unblocked`.
- **For `assignment_hours`, "new" is decided by the service, not by the coordinator.** Placing a `pending` task is new. Moving a held task is also new unless the current holder belongs to the same developer as the lane. A hand-back is exempt only if this lane has itself started the task before, as recorded by its own `task.started` event. A seat marked hours-exempt is never gated.
- **Only the developer who owns the lane's seat can waive a rule**, one rule for one placement, from `{web prefix}/dashboard/seats`. A coordinator cannot waive. The placement spends the waiver inside its own transaction, and only when the placement actually succeeds. A lane with no recorded seat has no waivers ([`PlacementWaivers.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/PlacementWaivers.php), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php), [`routes/web.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/web.php)).

A successful placement also returns `warnings`, which never block ([`PlacementRules.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/PlacementRules.php), [#344](https://github.com/robot-council/core/issues/344)):

- the title contains a word that needs a human (`delete`, `remove`, `retire`, `release`, `tag`, `publish`, `install`, `upgrade`, `rotate`, `spend`);
- every acceptance-criteria checkbox on the open ticket is ticked;
- the ticket is labeled `documentation` while functionality tickets in the same repository are placeable;
- a branch whose name carries the ticket's number exists with no open pull request. This is matched by name, so it may be unrelated.

### What the placement writes (#331)

Three events are written in the same transaction as the placement. If any of them fails, the placement rolls back with it ([#316](https://github.com/robot-council/core/issues/316), [#331](https://github.com/robot-council/core/issues/331), [#361](https://github.com/robot-council/core/pull/361), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)):

| Event | Who can read it | Contents |
| --- | --- | --- |
| `task.reassigned` | Every session | `Task #N reassigned.`, with `meta` `{task_id, to: "claimed", assigned_to}` |
| `placement.instruction` | The lane, and the placing coordinator's own developer's sessions | The coordinator's `directive`, verbatim, with `meta` `{task_id, hand_back, to: [lane]}` |
| `directive` | Every session | Text composed by the package: `Task #N was placed on session #L[ as a hand-back]. Its instructions are event #I, a placement.instruction addressed to that session: read the feed from after=I-1 to see them.` Its `meta` is `{targets: [lane], task_id, hand_back, instruction_id}` |

The coordinator's own words never go in the fleet-wide directive, because they may name an issue that another developer's agent is not allowed to read ([`FleetEventType.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/FleetEventType.php), [`FleetFeed.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetFeed.php)). The instruction is written first so that the directive can name its id. A lane whose bridge has already read past the instruction can read it back with `after` set to one less than that id ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)); see [[The Event Feed]] for why a lane's cursor can already be past it. **That read is also an acknowledgement:** it acknowledges everything through `instruction_id - 1`, so any event before the instruction that you had not yet read is skipped.

### What the lane does next

1. **Read the instruction.** Call `events_read` with `after` set to `instruction_id - 1` ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)). That read acknowledges everything through `instruction_id - 1`, so if you might be behind, read forward from your own last cursor instead until you reach the instruction.
2. **`task_start`.** This moves the task from `claimed` to `in_progress`.
3. **Create your branch, then report it with `task_branch`** or `POST {prefix}/api/tasks/{task}/branch` (needs `tasks:claim`). It works only while you hold the task and it is `in_progress` or `blocked`. A second report replaces the first. It writes no event ([#338](https://github.com/robot-council/core/pull/338), [`TaskBranchTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/TaskBranchTool.php), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)). The reported branch is how a pull request is matched back to the task ([below](#tasks-finished-by-github-318)).
4. **Finish** with `task_complete` or `task_fail`, or let GitHub finish the task.

**A task in `claimed` after a placement does not mean the lane has seen it.** A placement always lands as `claimed`. What shows the lane has taken the work up is its own `start`: the lane board reports `taken_up` only for `in_progress`, and marks the provenance `placed and told` for a coordinator placement and `chosen by the lane` for a claim ([`LaneBoard.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/LaneBoard.php), [`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php)).

## Tasks finished by GitHub (#318)

When the GitHub webhook is configured at `{prefix}/api/github/webhook`, GitHub events can finish held tasks ([#318](https://github.com/robot-council/core/issues/318), [`GitHubState.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/GitHubState.php), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)):

| GitHub event | Tasks affected | Result |
| --- | --- | --- |
| Issue closed | Held tasks whose `issue` is that issue (compared without case) | `done` |
| Pull request merged | Held tasks whose reported `branch` equals the pull request's head branch exactly, and whose `issue` is in the same repository. A pull request from a fork matches no task. | `done` |
| Pull request closed without merging | Same match as a merge | Released to `pending` |

- **A deleted or transferred issue frees no task.** Its work did not finish.
- **Only a held task moves.** A redelivered close cannot finish a task twice.
- **The match is re-checked in the write.** A task re-placed in the meantime is not finished by the previous lane's pull request.
- **The event is attributed to no session.** It is `task.completed` or `task.released`, with `meta` `{task_id, to, source: "github", released_from}`. It names the reason and never the issue.

A task with no reported branch cannot be matched to a pull request. Neither can a pull request opened from a fork, because the package records no head branch for one.

## When a session goes

A held task whose session has gone, or whose holder no longer exists, is released to `pending` by the presence sweep. The sweep runs every minute while `robot-council.schedule.sweep_sessions` is on, which is the default. The release writes `task.released` (`Task #N released: its session ended.`), attributed to no session, with `released_from` in `meta`. Ending a session with `DELETE {prefix}/api/sessions/{id}` marks it gone, and its tasks are released on the next sweep ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php), [`SessionPresence.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/SessionPresence.php), [`RobotCouncilServiceProvider.php`](https://github.com/robot-council/core/blob/v0.6.1/src/RobotCouncilServiceProvider.php)).

## Lane holds

A coordinator can record why an idle lane is held with `lane_hold`, and lift it with `lane_clear_hold` (`POST` and `DELETE {prefix}/api/lanes/{session}/hold`, both needing `coordinator:direct`). A lane that holds a task cannot be held. A `claim` or a `reassign` that gives a lane a task deletes that lane's hold in the same transaction ([#334](https://github.com/robot-council/core/issues/334), [`LaneHolds.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/LaneHolds.php), [`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php), [`routes/api.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/api.php)).
