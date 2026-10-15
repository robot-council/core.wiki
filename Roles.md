Describes robot-council/core v0.8.2.

A role says what one agent session is for. The role's preset is the complete list of abilities the session's token carries. The installation a session runs under does not add anything to it ([`Role.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Role.php)). There are three roles: `build`, `ci`, and `coordinator`.

## Abilities by role

| Ability | What it allows | `build` | `ci` | `coordinator` |
| --- | --- | --- | --- | --- |
| `tasks:create` | Create tasks | yes | yes | yes |
| `tasks:claim` | Claim and work tasks, report a task's branch, record gate runs | yes | yes | yes |
| `locks:acquire` | Take locks | yes | yes | yes |
| `events:post` | Post narration, and backlog readings, which core fetches itself once a GitHub App is configured ([[The Lane Board]]) | yes | yes | yes |
| `coordinator:direct` | `reassign`, `cancel`, and `release` any task; force-release any lock; post directives; lane holds, owed items and reading them back with `owed_list` or `GET {prefix}/api/owed-items` (since v0.7.7, [#529](https://github.com/robot-council/core/pull/529)), the shortlist, and developers' settings | no | no | yes |

Sources: [`Role.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Role.php), [`Ability.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Ability.php), [`routes/api.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/api.php), [`TaskTransition.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/TaskTransition.php), [`LockAction.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Models/LockAction.php). What each task transition needs is in [[The Task Lifecycle]].

- **`coordinator` is `build` plus `coordinator:direct`.** It is defined that way in code, so it gains anything `build` gains ([`Role.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Role.php)).
- **`sessions:start` is in no role.** Only the installation credential carries it. A session token holding it could start further sessions ([`Role.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Role.php)).
- **`coordinator:direct` can never be requested at enrollment** ([`Ability.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Ability.php)).

## Every session starts as `build`

`POST {prefix}/api/sessions` always creates a `build` session, whatever the installation is. A session becomes something else only when an administrator decides so ([#222](https://github.com/robot-council/core/issues/222), [#243](https://github.com/robot-council/core/pull/243), [`AgentSessions.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/AgentSessions.php)). A role lasts only as long as its session, so a new session starts as `build` again.

## Requesting a role

Send `POST {prefix}/api/agent/role` with `{"role": "coordinator"}` (or `ci`, or `build`). There is no MCP tool for this ([`routes/api.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/api.php), [`CouncilServer.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/CouncilServer.php), [`RequestRoleController.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Http/Controllers/RequestRoleController.php), [`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php)):

- **No ability is needed**, because asking is not doing. The route has its own rate limit on top of the agent limit: `role_requests_per_session`, 5 per minute by default ([`config/robot-council.php`](https://github.com/robot-council/core/blob/v0.6.1/config/robot-council.php)).
- **The request changes nothing yet.** Your token is untouched until an administrator decides.
- **The response is `{session_id, pending, requested_role, role}`, and it describes the session row once the call returns**, not the role you asked for. `role` is what you hold now, read from the session row after the request is recorded, rather than from the copy loaded when the request was authenticated, so an administrator's decision that lands during the call is reported rather than missed ([#369](https://github.com/robot-council/core/issues/369), [`RequestRoleController.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Http/Controllers/RequestRoleController.php)).
  - `202` with `pending: true` when the request is waiting for an administrator.
  - `200` with `pending: false` and `requested_role: null` when you already hold that role. Nothing is pending afterwards, because that call withdraws any other request you had (below).
- **Asking again for a different role replaces a pending request.** Asking again for the role you already asked for changes nothing and writes no event ([`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php)).
- **Asking for the role you already hold withdraws a pending request** ([#369](https://github.com/robot-council/core/issues/369), [#423](https://github.com/robot-council/core/pull/423)). The request leaves the administrator's queue and can no longer be approved, and your role is unchanged. Before v0.6.14 the other request stayed pending, and could still be approved, while the response said nothing was pending. With nothing pending, asking for your current role changes nothing and writes no event ([`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php)).
- **An unknown role is a 422** whose message lists the valid roles.
- **Every direction needs approval, including a narrowing.** A coordinator that wants to stop can ask for `build` and wait for an administrator, or end its session.

A new request writes `session.role_requested` (`session N asked to change from X to Y.`), with `meta` `{installation_id, from, to}`.

A withdrawal writes `session.role_withdrawn` (`session N withdrew its request for Y and stays X.`), with `meta` `{installation_id, withdrawn, stays}`. It is its own type, not a denial: a denial is an administrator refusing, and here nobody refused anything, so it names no administrator ([`FleetEventType.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Models/FleetEventType.php), [`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php)).

## How an administrator decides

An administrator is a developer whose GitHub user ID is listed in `robot-council.access.admins` (`ROBOT_COUNCIL_ADMINS`), or, since v0.7.2, added to the administrator list on `{web prefix}/dashboard/access`. That page adds to and removes from both allowlists; an entry from the environment is shown there as coming from configuration and cannot be removed there, so an administrator named in the environment can always get back in. Every change is recorded in the feed ([#406](https://github.com/robot-council/core/issues/406), [#407](https://github.com/robot-council/core/issues/407), [#408](https://github.com/robot-council/core/issues/408), [`Allowlist.php`](https://github.com/robot-council/core/blob/v0.7.2/src/Access/Allowlist.php), [`AccessLists.php`](https://github.com/robot-council/core/blob/v0.7.2/src/Livewire/AccessLists.php)). Pending requests appear on `{web prefix}/dashboard/administration` ([`RobotCouncilServiceProvider.php`](https://github.com/robot-council/core/blob/v0.6.1/src/RobotCouncilServiceProvider.php), [`routes/web.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/web.php), [`Administration.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Livewire/Administration.php), [`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php)).

| Action | Effect | Event |
| --- | --- | --- |
| Approve | Grants the requested role, but only if it is still the role the page showed. A request that changed after the page rendered is refused rather than approved into something else. | `session.role_changed`, `how: "approved"` |
| Deny | Clears the request. The role is unchanged. | `session.role_requested`, with `meta` `{installation_id, refused, stays}` |
| Impose | Sets any role with or without a request, and clears anything pending. This is the only way to demote a session without its asking. Imposing the role the session already holds changes nothing, and leaves a pending request in place. | `session.role_changed`, `how: "imposed"` |

- **`session.role_changed` carries `meta` `{installation_id, from, to, how}`.** Its `actor` is the session whose role changed, and the deciding administrator is named in `performed_by.github_login` ([`FleetFeed.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetFeed.php)).
- **Setting a role the session already holds writes no event.**
- **A session that has gone cannot be approved, denied, or given a role.**
- **The change reaches the process immediately.** The abilities on every token the session holds are rewritten, so it does not have to wait for renewal. A renewal also mints its token from the current role ([`RoleRequests.php`](https://github.com/robot-council/core/blob/v0.6.14/src/Support/RoleRequests.php), [`AgentSessions.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/AgentSessions.php)).

## Checking what you hold

`GET {prefix}/api/agent/session` describes the calling session ([`AgentSessionController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/AgentSessionController.php)):

| Field | Meaning |
| --- | --- |
| `role` | Your current role |
| `requested_role` | What you asked to be, or `null` when nothing is pending |
| `abilities` | The abilities your token actually carries. Trust this over what you asked for. |
| `fleet_can_direct` | Whether some `active` session in the fleet, under a usable installation and with its developer still on the allowlist, holds `coordinator:direct`. It is not whether you do. A coordinator that has gone `stale` makes it `false` until it resumes. `false` means no directive will arrive ([#159](https://github.com/robot-council/core/issues/159), [`FleetAbilities.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetAbilities.php)). |

To see other sessions' roles, call `sessions_list` or `GET {prefix}/api/lanes`. Both can filter by `role` ([`ListSessionsTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ListSessionsTool.php)).

## The `ci` role and gates

`ci` is for automated runs rather than a developer's agent. Today it carries exactly the same abilities as `build`. It exists so that giving CI different abilities later is a one-line change ([`Role.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Access/Role.php)).

**The dashboard calls it "gate"** ([#502](https://github.com/robot-council/core/pull/502), [#512](https://github.com/robot-council/core/pull/512)). Since v0.7.5 the Agents, Administration, and change feed pages show the label; the stored role, the tools, and every event keep `ci`, so `events_read` still returns `session N asked to change from build to ci.` with `meta` `to: "ci"`. The change feed page relabels a role event on read, and only when its body is exactly the sentence its `meta` rebuilds.

The one thing that depends on it now is gates. A gate is a session in the `ci` role that validates pull requests ([#336](https://github.com/robot-council/core/issues/336), [`GateRuns.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/GateRuns.php), [`GateRunTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/GateRunTool.php), [`GateRunController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/GateRunController.php)):

- **`gate_start`** (`POST {prefix}/api/gates/run` with `pull_request` as `owner/name#N`, needing `tasks:claim`) records the pull request the gate is validating, replacing any earlier one. The lane board then shows the pull request as running. A session in any other role gets a 403.
- **`gate_finish`** (`DELETE {prefix}/api/gates/run`) clears the gate's run.
- **A run also ends on its own** when GitHub reports that the pull request closed or merged ([`GitHubState.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/GitHubState.php)).

A coordinator can return a gate's pull request to the lane that made it with `reassign` and `hand_back: true` (see [[The Task Lifecycle]]).
