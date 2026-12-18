---
name: protect-time
description: Protect focus time or free up a block on the user’s calendars with Cocal. Use for “block two hours for deep work”, “protect my mornings”, “add focus time this week”, “clear my Thursday afternoon” or “free up time to prepare for X”. Scheduling a meeting with others and single event edits use their own workflows.
---

# Protect focus time and free up blocks

Use Cocal to give the user real stretches of uninterrupted time: either by holding
time that is already free, or by proposing the fewest meeting moves that open one up.
Explicit user instructions take precedence over this skill’s defaults. Preserve the
host’s permission controls and Cocal’s server-enforced confirmation flow.

When the user corrects how something was handled, save the lesson as the
learn-preferences workflow describes.

Tool names below are Cocal’s MCP names; use their host-exposed equivalents.

## Understand the goal

- Use `get-calendar-context` for the date, timezone, calendars, accounts and saved
  preferences (working hours, preferred focus times).
- Settle how long, how often, and when: a one-off block, a few this week, or a
  routine (“every weekday morning”). Ask only for what’s missing.
- Read the window with `search-events` (no `query`) before proposing anything; it
  returns no card. Use `list-events` instead when the user asked to see the
  calendar. A calendar that could not be read is unknown, not free; say so. Busy
  blocks on the user’s own calendar shared as free/busy only are busy, but can’t be
  moved through Cocal.

## Hold time that is already free

- Prefer one long block over several short ones. A two-hour stretch is worth more
  than four scattered half hours.
- Leave room around existing meetings rather than filling every gap, and don’t take
  the user’s lunch or the only free stretch on a heavy day unless they asked.
- Create the hold with `create-event` on the user’s own calendar, with no guests, a
  plain title (“Focus time”, or what it’s for: “Write Q3 plan”), and
  `transparency: "opaque"` so it shows as busy to others’ scheduling and to booking
  links that check that calendar. Use `"transparent"` (free) only when the user wants the time marked,
  not defended, and say which one you used.
- Google’s Focus time event type (`eventType: "focusTime"`, optionally declining
  conflicting invites) needs a Google Workspace account and the primary calendar.
  Outlook and iCloud Calendar refuse it; use a regular busy event there.
- For a routine, use one repeating event (`recurrence`) rather than many single ones.
- Several separate holds can go in one `create-event` call with an `events` batch.

## Free up a block by moving meetings

When the time isn’t free, plan before touching anything:

1. Find the block that needs the fewest and cheapest moves. Prefer moving the
   user’s own events with no guests, then internal or recurring meetings, and leave
   fixed commitments (external meetings, events others organize, travel, meals)
   where they are.
2. For each meeting to move, find a new time with `suggest-times`. Guests’ calendars
   aren’t checked, so say the new times are best-effort for them.
3. Show the plan as before and after: what moves where, who will be notified, and the
   block it opens. Get the user’s go-ahead on the plan.
4. Apply the moves with `update-event`, one meeting at a time when guests are
   involved, because each change that reaches guests may need its own confirmation.
   For a repeating meeting, pass the scope explicitly (usually this occurrence only);
   `update-event` otherwise changes the whole series.
5. Wait until every move has actually completed. A `pending_confirmation` preview
   has moved nothing: follow the confirmation flow and check `get-event-draft-status`
   for each staged move. Never repeat a staged or completed move; for an unclear
   result, read the affected events first. If any move is pending, discarded,
   expired or refused, don't create the hold: report what moved and what didn't,
   and revise the plan with the user.
6. After every required move succeeds, check the block again across the user's
   calendars with `search-events` over exactly that window. If it is still busy or
   coverage is incomplete, say so and settle the plan before creating the hold.
   Create the hold only when the fresh check supports it; the hold may itself need
   confirmation and isn't protected until that write succeeds.

An event the user was invited to can’t be moved by them. Suggest declining it with
`respond-to-event`, or asking the organizer, rather than editing it.

## Confirm and report

- If the server instructions say event confirmation is on, previews are the approval
  step for writes they cover. A move that reaches guests may come back
  `pending_confirmation`: keep its `draftId`, don’t repeat the call, and use
  `get-event-draft-status` before saying it happened.
- Otherwise moves are written immediately and
  guests are notified.
- If a write is refused, explain it and adjust the plan; don’t retry it unchanged.

End with the block that is now protected, what moved (or is waiting for
confirmation), and anything that still blocks it.
