---
name: one-by-one
description: Processes a list of requested changes one step at a time. Use when the user asks to apply multiple points one by one.
---

# One-by-one changes

Process requested changes one step at a time. Wait for explicit user
commands to apply, to commit, or to do both together for each step.

## Input

Take the requested points from the user message. If the user gives no
points, ask for them and stop.

## Plan

Inspect the relevant files before you write the plan. Do not change any
files.

Build an ordered list of all points:

- Use numbers (`1.`, `2.`, `3.`) for top-level points.
- Split each large point into small subpoints that the user can review
  and commit separately.
- Use lowercase letters (`a.`, `b.`, `c.`) for subpoints, and label them
  with their parent number (`1a`, `1b`, `1c`).

Each point without subpoints is one step. Each subpoint is one step.

Reply with the full numbered list at the start, then present the first
step.

## Propose

Work on one step at a time, in list order. Read the current files on disk
so the diff matches the current state. Do not change any files.

Present the current step in this form:

    ## <label>. <title>

    ### Brief

    <What this step changes and why.>

    ### Impact

    <Behavior changes, risks, and side effects.>

    ### Diff

    ```diff
    <Exact unified diff of the proposed edits.>
    ```

Stop and wait for the user to command apply, apply and commit, or
changes.

If the user requests changes to the proposal, update it and present
`Brief`, `Impact`, and `Diff` again without changing any files.

If the user asks to skip the current step, do not change any files, mark
the step skipped, and present the next step.

## Apply

Change files only after the user commands to apply the current step.

Apply only the approved diff for the current step. If the user commanded
only apply, report the changed files and wait for the commit command. Do
not commit and do not present the next step.

## Commit

Commit only after the user commands to commit the current step, either
on its own or together with apply.

Use the `commit` skill to stage and commit only the files changed in the
current step. Pass the step brief as the reason.

Report the commit result, then present the next step. If no steps remain,
report that all steps are complete and stop.

## Limits

- Do not change files before the user gives the apply command.
- Do not commit before the user gives the commit command.
- Do not combine multiple steps into one proposal, edit, or commit.
- Do not start the next step until you commit or skip the current step.
