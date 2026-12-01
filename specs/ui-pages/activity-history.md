# Activity history

**Route:** `/activities/:id/history`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + medium-width `StandardPage`

## Purpose

Review recorded changes and participation history for an activity.

## Structure

- Page title and activity name in the header, with a back action to activity detail.
- History rows/cards displayed in chronological list form with date/time information.
- Load-more action appends additional records when available.

## Key states

- Loading.
- No history records.
- Populated history with additional records available or fully loaded.
- Activity not found.
