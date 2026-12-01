# Squad settings

**Route:** `/squad-settings`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Configure the active squad and its match planning options.

## Structure

- Page header with title and supporting description.
- Settings sections in a single reading column, grouped by topic: squad category, match formats, formations, periods, match planning, Spond integration, and squad deactivation.
- Each section keeps its related fields and actions together.
- Destructive or unlink actions require confirmation.

## Key states

- Saved/unsaved form values.
- Validation or save errors.
- Spond connection status.
- Confirmation before unlinking or deactivation.
