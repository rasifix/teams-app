# Sign in and registration

**Route:** `/login` (registration is selected with a query parameter)  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`AuthShell`](../ui-layouts.md#authshell)

## Purpose

Authenticate an existing user or create an account.

## Structure

- Centered authentication panel with a heading that changes between sign-in and registration.
- Short prompt with an action to switch between the two modes.
- Registration adds first and last name fields.
- Email and password fields, submit action, and password-recovery link.
- Inline success notices and errors appear within the panel.

## Key states

- Sign-in and registration modes.
- Submitting/disabled form.
- Logged-out notice, registration notice, authentication failure, or validation feedback.
