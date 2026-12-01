# Shared UI layouts

These blocks describe shared page structure. Page specs reference them and document only page-specific content. This file describes the current application structure; update it when the shared shell changes.

## `AppShell`

- Global header at the top of every route.
  - Brand mark and app name; on selected-squad routes, the brand label uses the active squad name.
  - On authenticated routes, primary navigation links to Members, Activities, Shirts, Squad settings, and Statistics.
  - Account preferences and sign-out controls when authenticated; sign-in action when signed out.
  - At narrow widths, navigation and account actions move into the expandable menu.
- API status feedback below the header.
- Main route content below the status region.
- No shared footer is currently rendered.

## `StandardPage`

- Use the shared page container and responsive gutters from the UI system.
- Optional page header: title, supporting description, and page-level actions.
- Page-specific sections follow in reading order, with section headings preceding their content.
- On narrow screens, preserve the same content order and allow action groups and data views to adapt or scroll.

## `PageTabs`

- A labeled navigation tab row appears below the page header or summary content it controls.
- Active tab reflects the current route.
- Tabs may fit/scroll at narrow widths; preserve readable labels and keyboard navigation.

## `ActionDock`

- Persistent action area at the bottom of a focused editing workflow.
- Shows the current save/validation state alongside the primary and secondary actions.
- On narrow screens, actions remain reachable without obscuring the editable content.

## `AuthShell`

- Centered authentication or selection panel on a restrained page background.
- Used by sign-in, account recovery, email verification, and squad selection flows.
- Keep form or selection content as the visual focus.

