# Activities

**Route:** `/activities`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Browse and create squad activities such as matches and tournaments.

## Structure

- Page header with title, description, Spond import action, and add-activity action when available.
- Future activities section followed by past activities section; each section heading includes its item count.
- Activity cards open the activity detail route.
- Add action opens the activity form.

## Key states

- Loading or no activities.
- Only future or only past activities.
- Spond-linked management.
- Load or action errors.
