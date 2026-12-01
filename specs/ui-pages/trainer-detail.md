# Trainer detail

**Route:** `/trainers/:id`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`StandardPage`](../ui-layouts.md#standardpage)

## Purpose

Review one trainer's profile, assigned activities, and training history.

## Structure

- Back/navigation toolbar followed by trainer name and optional email.
- Activity section lists assigned or related activities; activity cards open activity detail.
- Training history section shows related records with dates.
- Delete action is available where permitted and uses confirmation.

## Key states

- Loading, load error, or trainer not found.
- No related activities or history.
- Delete confirmation and operation errors.
