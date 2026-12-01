# Team detail

**Route:** `/activities/:eventId/teams/:teamId`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Review and configure one team within an activity.

## Structure

- Back/navigation toolbar and team title in the page header.
- Team actions dropdown contains Edit and, for eligible tournament teams,
  Remove team.
- Team switcher in the header when the activity has multiple teams.
- Responsive two-column content: team properties and selected roster.
- Team properties include logistics, responsible people, shirt assignment, and formation when applicable.
- Roster section shows selected players and provides edit/remove actions when allowed.
- Team editing and assignment actions open focused dialogs.
- Remove team is available to admins and trainers for an active Tournament in
  the planning phase when at least two Teams remain. It requires confirmation
  and returns to Activity Detail after success.
- Lineup planning action opens the lineup editor when configured.

## Key states

- Loading or team not found.
- Cancelled activity shown read-only.
- Empty roster or roster at its limit.
- Confirmation/reason prompt when removing a player if required.
