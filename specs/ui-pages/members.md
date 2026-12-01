# Members

**Routes:** `/members/players`, `/members/trainers`, `/members/guardians`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage) + [`PageTabs`](../ui-layouts.md#pagetabs)

## Purpose

Browse and manage people associated with the active squad.

## Shared structure

- Page header with title, description, and Spond import action.
- Tabs: Players, Trainers, Guardians.
- Tab content is a panel with a count-bearing section heading and relevant actions.
- Selecting a person opens that person’s detail route.

## Players tab

- Level and birth-year filters; trial and inactive switches.
- Birthday calendar action when permitted.
- Add action when not Spond-managed.
- Filtered player list.

## Trainers tab

- Duplicate review and add actions when not Spond-managed.
- Trainer list.

## Guardians tab

- Guardian cards/list.
- Duplicate warning and resolution when applicable.
- Edit action opens a management modal.

## Key states

- Empty member lists or filtered player results.
- Spond-managed actions are read-only/hidden as appropriate.
- Duplicate guardian/trainer warnings.
- Import feedback and operation errors.
