# Player detail

**Route:** `/players/:id`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Review and manage one player's profile, guardians, and activity record.

## Structure

- Back/navigation toolbar followed by player name and contextual actions.
- Profile summary and player properties in responsive sections.
- Guardian section with linked guardian details and management actions.
- Activity/statistics history and related activity links.
- Edit, invitation, and delete actions appear according to permissions and integration state.

## Key states

- Loading, load error, or player not found.
- Missing optional profile/guardian data.
- Guardian edit/removal feedback and delete confirmation.
