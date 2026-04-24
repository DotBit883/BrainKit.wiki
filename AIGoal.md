# AIGoal
Represents a **decision the AI can make**.

A Goal answers the question:

> “What should I do right now?”

Each Goal produces a **score**, and the Brain selects the Goal with the highest value.

## Properties
### `Controller`
The owning `AAIController`.

Use this to:
* Access the Pawn
* Read gameplay state
* Communicate with other systems

### `DebugName`
A name used for debugging.

Displayed in the debug UI to help identify which goal is active.

## Lifecycle
A Goal follows this lifecycle:
1. **Score is evaluated**
2. Highest scoring Goal is selected
3. `OnActivated` is called
4. Goal begins returning Actions via `GetNextAction`
5. Actions run and report results
6. `OnActionFinished` is called
7. If another Goal scores higher → `OnDeactivated`

## Result Types
### Success
Action completed as expected.

### Failed
Action could not complete.

### Running
Action is still in progress.

## Functions
### `Score()`
Returns how important this Goal is (Higher value = higher priority).

**Example ideas**
* Return health percentage (low health → high score for fleeing)
* Return distance to enemy (closer → higher score for attacking)

### `OnActivated()`
Called when this Goal becomes the **active Goal**.

Use this to:
* Reset internal state
* Initialize variables (e.g. `CurrentStep = 0`)

### `OnDeactivated()`
Called when this Goal is no longer the active Goal.

Use this to:
* Clean up state
* Stop long-running logic if needed

### `GetNextAction()`
Returns the next `AIAction` to execute.

This is where you define **how the goal progresses**.

Most Goals use a simple step system:
* Step 0 → Move to target
* Step 1 → Perform interaction

Return a different Action depending on the current state.

### `OnActionFinished(Action, Result)`

Called when an Action completes.

Parameters:
* `Action` → The action that finished
* `Result` → Success, Failure, etc.

Use this to:
* Advance to the next step
* Retry logic
* Abort the goal if needed

## Example Pattern
A simple multi-step Goal:
```
OnActivated:
  CurrentStep = 0

OnDeactivated:
  CurrentStep = 3

GetNextAction:
  Step 0 (Move) -> ActionMove(TargetLocation = Bed)
  Step 1 (Sleep Start) -> ActionAnim(Animation = SleepStart)
  Step 2 (Sleep Loop) -> ActionAnim(Animation = SleepLoop)
  Step 3 (Sleep End) -> ActionAnim(Animation = SleepEnd)
  Step 4 (Done)

OnActionFinished:
  If Success -> CurrentStep++
```