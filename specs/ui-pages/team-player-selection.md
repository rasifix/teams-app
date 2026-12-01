# Team player selection

**Route:** `/activities/:eventId/teams/:teamId/select-players`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + medium-width `StandardPage` with bottom [`ActionDock`](../ui-layouts.md#actiondock)

## Purpose

Choose which eligible players belong to a team.

## Structure

- Header names the destination team and shows selection context/counts.
- Filter controls narrow the available player list.
- Two side-by-side panels show selected and unselected players, each with a count.
- Players can be moved between lists using supported drag/drop and explicit controls.
- Bottom action dock contains cancel and save actions plus validation/error feedback.

## Key states

- Loading or team not found.
- Empty selected or available list.
- Selection constraints and validation messages.
- Unsaved changes and save errors.
