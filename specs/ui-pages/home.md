# Home

**Route:** `/`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Introduce the app to signed-out visitors; give signed-in users a quick overview and squad switcher.

## Structure

- Page header with title and short description.
- Signed out: sign-in and registration actions; three feature cards in a three-column grid (members, activities, statistics).
- Signed in: dashboard grid with upcoming activities on the primary side and squad management on the secondary side.
  - Upcoming activity section shows up to five items, an empty state when none exist, and a link to all activities.
  - Squad section lists squads, marks the active squad, and offers squad creation.
- Squad creation opens a modal; selecting another squad updates the active workspace.

## Key states

- Signed-out introduction.
- Signed-in dashboard.
- No upcoming activities.
- Squads loading, load error, or empty list.
