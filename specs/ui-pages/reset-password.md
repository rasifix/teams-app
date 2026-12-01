# Password reset

**Route:** `/reset-password`  
**Layout:** [`AppShell`](../ui-layouts.md#appshell) + [`AuthShell`](../ui-layouts.md#authshell)

## Purpose

Request a password reset email or set a new password using a reset link.

## Structure

- Centered authentication panel with a heading and short description.
- Without a reset token: email field and request action.
- With a reset token: new password and confirmation fields, followed by the update action.
- Inline request, success, and failure feedback.
- Link back to sign-in.

## Key states

- Request form.
- New-password form.
- Submitting, success, invalid/expired link, and request error.
