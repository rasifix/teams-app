# Activity detail

**Route:** `/activities/:id`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

View and manage one squad activity, including its teams and lifecycle.

## Structure

- Activity title and contextual actions in the page header.
- Adjacent activity navigation below the header.
- Activity metadata and lifecycle/status information.
- Teams panel with team cards and available team creation or management actions.
- Activity-level actions can include edit, cancel/restore, delete, and history access according to the activity state.
- Team cards open team detail.

## Key states

- Loading, load error, or activity not found.
- Active versus cancelled activity; cancelled content is read-only.
- Empty teams and populated teams.
- Confirmation dialogs for destructive or lifecycle actions.
