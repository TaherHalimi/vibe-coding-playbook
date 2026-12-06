# Workflow

## The loop

```
goal -> smallest version -> tests -> run -> read diff -> commit -> next slice
```

Keep each loop to something you can verify in a few minutes. If a step is too big to check, split it.

## Before you start

- [ ] One-paragraph goal written down
- [ ] Project instructions file in place (see `CLAUDE.md.template`)
- [ ] Clean git state, on a branch
- [ ] You know the exact commands to build and test

## While building

- [ ] Ask for a plan first on anything bigger than one file, and edit the plan
- [ ] Tests exist for every branch that moves value or enforces access
- [ ] You ran the tests yourself and saw them pass
- [ ] You read every changed file once
- [ ] Secrets are in environment variables, never in files

## Before you publish

- [ ] README says what it is, how to run it, and what it is not (for example "unaudited")
- [ ] No private keys, RPC keys or personal data anywhere in history (`git log -p` search)
- [ ] License file present, with your name
- [ ] Build or tests pass on a fresh clone

## Rule of thumb

The agent is fast but does not know what you meant. Anything you can check with a command (tests, type checks, a build) you should check with that command, not by asking the agent if it is right.
