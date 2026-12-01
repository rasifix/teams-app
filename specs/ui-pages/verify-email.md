# Email verification

**Route:** `/verify-email`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`AuthShell`](../ui-layouts.md#authshell)

## Purpose

Show the result of verifying an account email from its verification link.

## Structure

- Centered authentication panel with a verification heading.
- Status message for progress, success, or failure.
- On success, provide a link to sign in.

## Key states

- Verification in progress.
- Verification succeeded.
- Missing, invalid, or expired token error.
