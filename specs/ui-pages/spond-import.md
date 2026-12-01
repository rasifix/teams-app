# Spond import

**Route:** `/spond-import`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + medium-width `StandardPage`

## Purpose

Connect to Spond or synchronize selected Spond data with the active squad.

## Structure

- Page header identifies the import flow and current step, with a close/cancel action.
- Segmented progress indicator shows the current wizard step.
- One focused card contains the current step's fields, review content, or result summary.
- Flow steps cover credentials, group selection, optional date range, difference review, linked status, and results as applicable.
- Step-specific back, continue, and confirm actions stay with the wizard content.

## Key states

- Initial connection or linked synchronization.
- Credentials and group loading/errors.
- No changes to import.
- Review differences, successful link/sync, and operation errors.
