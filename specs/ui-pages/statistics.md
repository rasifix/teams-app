# Statistics

**Routes:** `/statistics/player-statistics`, `/statistics/event-participation`, `/statistics/team-selections`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage) + [`PageTabs`](../ui-layouts.md#pagetabs)

## Purpose

Review participation and team-selection patterns over a selected period.

## Structure

- Page header with title, description, and period selector.
- Four summary cards: player count, event count, average acceptances per player, and average selections per player.
- Tabs: Player statistics, Event participation, Team selections.
- Selected report appears below the tabs. Rows can navigate to the related player, activity, or team detail.

## Key states

- Empty data for the selected period.
- Changing the period updates summaries and report.
- Report-specific empty or error states.
