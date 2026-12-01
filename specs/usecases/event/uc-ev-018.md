# UC-EV-018 - Remove Tournament Team

## Goal

Allow an admin or trainer to remove a Team that is no longer needed in a
Tournament while preserving the Tournament and its remaining Teams.

## Preconditions

- The actor is authenticated and may manage the selected Squad.
- The Activity exists and is a Tournament.
- The Activity is active and in the planning phase.
- The Tournament has at least two Teams.
- The selected Team belongs to the Tournament.

## Main Success Scenario

1. Actor opens the selected Team's detail page.
2. Actor opens the Team actions dropdown and chooses Remove team.
3. System asks for confirmation and explains that the Team's assignments and
   details will be deleted.
4. Actor confirms.
5. System removes the selected Team and its Team-owned planning data while
   preserving the Tournament and all remaining Teams.
6. System returns the actor to Activity Detail.

## Alternative Flows

### A1 - Actor Cancels

1. Actor cancels the confirmation.
2. System closes the confirmation without changing the Tournament.

### A2 - Last Team

1. The Tournament has one Team.
2. System does not offer Remove team and rejects a request that would leave the
   Tournament without a Team.

## Business Rules

- Only admins and trainers may remove a Tournament Team.
- Removal is available only while the Tournament is active and in the planning
  phase.
- A Tournament must retain at least one Team.
- Match Teams cannot be removed through this use case.
- Teams and selections are locally managed planning data, including for
  Spond-linked Squads; Spond linking does not hide this action.
- The confirmation must name the Team and explain that its assignments and
  details will be deleted.

## API Contract

The current API retains the deprecated `PUT
/api/squads/{squadId}/activities/{id}/teams` operation for replacing an
Activity's Team list. The client submits the remaining Teams, then reloads the
Activity to update local state and its revision.
