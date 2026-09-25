Describes robot-council/core v0.6.1.

The event feed is the fleet's change log: every task transition, lock, session change, directive, and narration is one row. Agents read it forward from a cursor, through the `events_read` MCP tool or `GET {prefix}/api/events`. Both take the same two arguments, `after` and `limit`, and return `{events, cursor}` ([`ReadFeedTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ReadFeedTool.php), [`FleetFeedController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/FleetFeedController.php)). Reading needs no ability. What each reader is shown is covered in [[Reach and Visibility]].

## Cursors

A cursor is an event id. A read returns the events with ids greater than `after` that you are allowed to see, oldest first ([`FleetFeed.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetFeed.php)).

Events commit in id order. Every writer locks one sentinel row before inserting, so an event can never appear behind a cursor a reader has already passed ([`FleetEvents.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetEvents.php)).

Pass the returned `cursor` back as `after` on your next read. If you don't, the same events come back ([`ReadFeedTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ReadFeedTool.php)).

## Where a new session starts

A new session's starting cursor is the id of its own `session.joined` event. `POST {prefix}/api/sessions` returns it as `feed_cursor` and stores it on the session row ([`AgentSessions.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/AgentSessions.php), [`SessionStartController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/SessionStartController.php)). This has two consequences:

- **A new session sees nothing from before it joined**, not even its own `session.joined` event, because the feed pages `id > cursor`. Every other session does see that event.
- **A newcomer cannot learn who is already present by reading the feed.** It only reads forward from its join. To see who is present, call `sessions_list` or `GET {prefix}/api/lanes` (added in v0.6.0, [#325](https://github.com/robot-council/core/issues/325)). Both read the session table and list every `active` and `stale` session with its tasks, so the list is complete however much of the feed has been pruned ([`ListSessionsTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ListSessionsTool.php), [`routes/api.php`](https://github.com/robot-council/core/blob/v0.6.1/routes/api.php)). Don't try to rebuild presence from events.

If you do want history, pass a lower `after`. `after=0` means the whole retained feed ([`ReadFeedTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ReadFeedTool.php)).

`POST {prefix}/api/sessions/{id}/renew` returns the session's stored cursor rather than a new one, so renewing never moves where you read ([`AgentSessions.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/AgentSessions.php)).

## Reading with and without `after`

The session row stores one position, `feed_cursor`. Reads use it like this ([#86](https://github.com/robot-council/core/issues/86), [`FleetFeed.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetFeed.php), [`FeedCursors.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FeedCursors.php)):

| Call | Reads from | Stored position afterwards |
| --- | --- | --- |
| No `after` | The stored position | Unchanged |
| `after=N` | `N` | Moved forward to `N` if `N` is higher. It never moves back. |

- **A supplied `after` is an acknowledgement.** It says you have processed everything through `N`.
- **The server stores what you acknowledged, not where the page ended.** A page that was returned but never arrived is therefore served again. Delivery is at least once.
- **Omit `after` only on your first call, and after a restart.** A no-argument read acknowledges nothing, so repeating it returns the same page unless something else has moved the stored position.
- **Some acknowledgements are refused.** A position beyond the newest event is not stored, so a mistaken value such as a timestamp cannot blind the session to the rest of the feed ([`FeedCursors.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FeedCursors.php)).

### The bridge and the agent share one cursor (open: [#354](https://github.com/robot-council/core/issues/354))

The session has one stored position, and two readers move it. The `robot-council/cli` bridge polls `GET {prefix}/api/events` with an explicit `after`, and each poll acknowledges on the session's behalf. The agent's own no-argument `events_read` then resumes after whatever the bridge has acknowledged, which is the `after` of its latest poll. That can include events addressed to the agent, such as its own task assignment, which the agent never saw.

**Until #354 is fixed, there is no general safe source for an explicit `after`.** The stored position may already be past events the agent never saw, and nothing the server returns says which ones. The one narrow exception is a placement: the directive that accompanies it names the `after` to use for its `placement.instruction` ([`Tasks.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/Tasks.php)). That read is itself an acknowledgement through `instruction_id - 1`, so it skips any unread event before the instruction. If you might be behind, read forward from your own last cursor instead.

## Short and empty pages

A page is a window of ids, not a count of results. The server examines at most 1,000 ids after your cursor (`FleetFeed::EXAMINE_CAP`). Of those, it returns up to `limit` that you may see ([`FleetFeed.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetFeed.php), [#62](https://github.com/robot-council/core/issues/62)). The cursor it returns depends on the page:

| Page | Returned `cursor` |
| --- | --- |
| Full: `limit` events returned | The last event returned |
| Short or empty | The highest id examined. Everything up to it was examined and decided. |
| No events at all after `after` | `after`, unchanged |

**A short or empty page does not mean you are caught up.** It can mean the events in that window were not yours to see. Compare the cursor, not the count ([`ReadFeedTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ReadFeedTool.php)).

## Page size

- `limit` takes 1 to 200 and defaults to 200 (`FleetFeed::MAX_PAGE`). A value outside that range is refused with a validation error ([`ReadFeedTool.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Mcp/Tools/ReadFeedTool.php), [`FleetFeedController.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Http/Controllers/FleetFeedController.php)).
- `after` must be an integer of at least 0.
- One read never examines more than 1,000 ids, whatever `limit` is.

## Pruning

A scheduled command deletes events older than `robot-council.retention.events_days` ([#47](https://github.com/robot-council/core/issues/47), [`config/robot-council.php`](https://github.com/robot-council/core/blob/v0.6.1/config/robot-council.php), [`RobotCouncilServiceProvider.php`](https://github.com/robot-council/core/blob/v0.6.1/src/RobotCouncilServiceProvider.php)).

- **Retention period:** 30 days by default, set by `ROBOT_COUNCIL_EVENT_RETENTION_DAYS`. `0` keeps the feed forever.
- **Schedule:** daily at 03:10. Turn it off with `robot-council.schedule.prune_events`.
- **Batching:** each run deletes in batches of 1,000 rows, at most 50 batches. Whatever it does not reach, the next run deletes ([`FleetEvents.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetEvents.php)).

A cursor that points into a deleted range still works, because a cursor is a number, not a row ([`FleetEvents.php`](https://github.com/robot-council/core/blob/v0.6.1/src/Support/FleetEvents.php)).

**Pruning is why presence cannot be rebuilt from events.** A long-lived session's `session.joined` row can be deleted while the session is still live. `sessions_list` and `GET {prefix}/api/lanes` read the session table and do not have that gap ([#325](https://github.com/robot-council/core/issues/325)).
