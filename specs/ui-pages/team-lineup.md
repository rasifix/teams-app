# Team lineup

**Route:** `/activities/:eventId/teams/:teamId/lineup/*`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + feature-specific lineup canvas and bottom [`ActionDock`](../ui-layouts.md#actiondock)

## Purpose

Plan player positions across the periods of a match.

## Structure

- Header identifies the activity, team, match format, and formation.
- Period tabs plus a summary tab.
- Period view: formation editor and player bench in an editor grid; assign players to formation slots or bench.
- Summary view: period-by-period assignments, shirt-number information, and lineup constraint notices.
- Bottom action dock shows save status and cancel/save actions.
- Leaving with unsaved edits opens a dialog to save, discard, or continue editing.

## Key states

- Loading, team not found, or missing match-format/formation configuration.
- Cancelled activity is read-only.
- Roster mismatch or minimum-period constraint warning.
- Unsaved edits, save progress, and save error.
