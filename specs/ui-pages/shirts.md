# Shirts

**Route:** `/shirts`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Track shirt sets and their inventory for the active squad.

## Structure

- Page header with title including set count and supporting description.
- Shirt-set cards/list as the main content; each set exposes its shirts and set-level actions.
- Add-set action appears with the collection; set and shirt forms use modals.

## Key states

- Loading.
- No sets with a create prompt.
- Populated inventory.
- Validation errors and delete confirmation.
