# Squad selection

**Route:** `/squads`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`AuthShell`](../ui-layouts.md#authshell)

## Purpose

Choose or create a squad before entering its workspace.

## Structure

- Selection panel with title and short instruction.
- Vertical list of selectable squad cards with name and available category/identifier metadata.
- Create-squad action at the end of the list; opens the shared squad form modal.
- Selecting a squad initializes it and returns to Home.

## Key states

- Loading.
- Load failure with retry.
- Populated list or no squads with create action.
- Create error.
