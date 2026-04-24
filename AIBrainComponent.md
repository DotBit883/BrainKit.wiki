# AIBrainComponent
The **core runtime system** of BrainKit.

It is responsible for:
* Selecting the best Goal
* Running the current Action
* Coordinating execution flow between both

## Overview
The Brain is the “decision loop” of the AI.

Every tick it:
1. Evaluates all Goals
2. Selects the highest scoring Goal
3. Runs the Goal’s Actions
4. Repeats continuously

## Properties
### `Goals`
A list of all possible Goals the AI can choose from.
* Instanced (each AI has its own Goal instances)
* Evaluated every tick via `Score()`

Each Goal is responsible for:
* Returning its priority score
* Producing Actions when active

### `ActiveGoal`
The currently selected Goal with the highest score.
* Only one Goal is active at a time
* Changes dynamically based on scoring

When this changes:
* Previous Goal receives `OnDeactivated()`
* New Goal receives `OnActivated()`

### ActiveAction
The currently running Action produced by the Active Goal.

Only one Action runs at a time per Brain.

## Brain Variables System
Automatically collects Blueprint variables tagged with:
`Category = "Brain"`

These variables are shown in the debug overlay.

Example use:
* Hunger
* Fear
* Distance to target
* Noise level