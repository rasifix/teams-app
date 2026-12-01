# UI page specs

Page specs for the app's main destinations. Shared page structures are defined in [ui-layouts.md](../ui-layouts.md); visual tokens and component rules are in [ui.md](../ui.md).

## Entry points

- [Home](home.md) — `/`
- [Squad selection](squad-selection.md) — `/squads`
- [Sign in and registration](login.md) — `/login`
- [Password reset](reset-password.md) — `/reset-password`
- [Email verification](verify-email.md) — `/verify-email`

## Main navigation

- [Members](members.md) — `/members/players`, `/members/trainers`, `/members/guardians`
- [Activities](activities.md) — `/activities`
- [Shirts](shirts.md) — `/shirts`
- [Statistics](statistics.md) — `/statistics/*`
- [Squad settings](squad-settings.md) — `/squad-settings`

## Activity and team workflows

- [Activity detail](activity-detail.md) — `/activities/:id`
- [Activity history](activity-history.md) — `/activities/:id/history`
- [Spond import](spond-import.md) — `/spond-import`
- [Team detail](team-detail.md) — `/activities/:eventId/teams/:teamId`
- [Team player selection](team-player-selection.md) — `/activities/:eventId/teams/:teamId/select-players`
- [Team lineup](team-lineup.md) — `/activities/:eventId/teams/:teamId/lineup/*`

## Person details

- [Player detail](player-detail.md) — `/players/:id`
- [Trainer detail](trainer-detail.md) — `/trainers/:id`

## Statistics reports

- [Player statistics](player-statistics.md) — `/statistics/player-statistics`
- [Event participation](event-participation.md) — `/statistics/event-participation`
- [Team selections](team-selections.md) — `/statistics/team-selections`
