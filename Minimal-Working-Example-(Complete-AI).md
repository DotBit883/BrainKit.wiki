# Minimal Working Example (Complete AI)

## Step 1: Create the Brain
Create a Blueprint:

`BP_ExampleBrain -> extends AIBrainComponent`
### Setup:
* Add one Goal to the Goals array
  * `BP_MoveToGoal`

That’s it. No logic needed here.

## Step 2: Create the Goal
Create:
`BP_MoveToGoal -> extends AIGoal`

### Score()
We want this goal to always be active:
`return 1.0`

### OnActivated()
Optional setup:
* Print: "Goal Activated"

### GetNextAction()
Return a movement action:
* Construct and return `BP_MoveToAction`

Example logic:
* Always return the same Action for simplicity

### OnActionFinished()
For this minimal example:
* Do nothing OR restart loop automatically

Optional:
* Print result (Success / Failed)

## Step 3: Create the Action
Create:
`BP_MoveToAction -> extends UAIAction`

This is where the AI actually does something.

### Variables
Add:
* `TargetLocation` (Vector)

You can set this manually or hardcode it for testing.

### OnStart()
Start movement:
* Get Controller Pawn
* Call `AI MoveTo` or equivalent node
* Move toward `TargetLocation`

### Tick()
Optional:
* Check distance to target
* Update debug info

Keep it lightweight.

### IsFinished()
Return:
* `Success` -> if pawn reached target
* `Running` -> otherwise

Example logic:
```
If Distance(Pawn, TargetLocation) < AcceptableRadius -> Success
Else -> Running
```

### OnEnd(Result)
* Print result (Success / Failed)
* Stop movement if needed

## Step 4: Hook It Up
1. Place an AI character in the level
2. Assign:
   1. AIController
   2. Brain Component (`BP_ExampleBrain`)
3. Set a valid `TargetLocation` in the Action


## Step 5: Run the Game
When you press Play:

You should see:
* Goal becomes active
* Action starts
* AI moves to target
* Action completes
* Loop restarts

## What Just Happened?
Here is the full flow:

<img width="1225" height="294" alt="GoalActionWorkflow" src="https://github.com/user-attachments/assets/978db867-3740-4d95-97e0-ed4fc94b69d2" />
