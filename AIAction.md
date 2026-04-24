# AIAction
Represents a ****single executable step**** performed by the AI.

An Action answers the question:

> __“How do I do this?”__

Goals decide __what__ to do.
Actions define __how__ it gets done.

## Overview
`AIAction` is responsible for ****executing behavior over time****.

Created and returned by a Goal
* Runs until it reports completion
* Returns a result (`Success`, `Failed`, or `Running`)
* Notifies the Goal when finished

Actions are typically short, focused tasks like:
* Move to a location
* Play an animation
* Wait for a condition

## Properties
### `Controller`
The owning `AAIController`.

Use this to:
* Access the Pawn
* Move the character
* Query world state

### `DebugName`
Used for debugging.

Displayed in debug UI to show the current running action.

## Lifecycle
An Action follows this flow:

1. `OnStart()` is called once
2. `Tick()` is called every frame (or interval)
3. `IsFinished()` is checked repeatedly
4. When finished:
   1. `OnEnd(Result)` is called
   2. Result is sent back to the Goal

## Result Types
### Success
Action completed as expected.

### Failed
Action could not complete.

### Running
Action is still in progress.

## Functions
### `OnStart()`
Called once when the Action begins.

Use this to:
* Start movement
* Play animations
* Initialize variables

### `Tick(DeltaTime)`
Called every frame (or update interval).

Use this to:
* Update progress
* Check conditions
* Drive continuous behavior

### `IsFinished()`
Returns the current state of the Action.

* `Running` -> continue ticking
* `Success` -> action completed
* `Failed` -> action failed

This is where you decide when the Action ends.

### `OnEnd(Result)`
Called when the Action finishes or is interrupted.

Use this to:
* Stop animations
* Clean up state
* Reset temporary changes

## Example Pattern
A simple “Move To Target” Action:

```
OnStart:
  Start MoveTo(Target)

IsFinished:
  If reached target -> Success
  If path failed -> Failed
  Otherwise -> Running

OnEnd:
  Stop movement (if needed)
```

## How Actions Work with Goals
1. Goal returns an Action via `GetNextAction()`
2. Action runs until completion
3. Result is sent back to the Goal via `OnActionFinished`
4. Goal decides what to do next