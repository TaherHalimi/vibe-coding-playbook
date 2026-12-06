# Prompts

Replace the `<...>` parts.

## Plan

> I want to build <thing> for <user>. It is done when <testable condition>. Propose the smallest version, the files you'd create, and what you would leave out. Don't write code yet.

## Build one slice

> Implement only <slice> from the plan. Write the tests in the same change. Then run `<test command>` and show me the real output.

## Smart contract

> Write <contract> in Solidity <version> using OpenZeppelin <version>. List every function that moves tokens or changes permissions, and write a test for each success path and each revert. Use custom errors. Do not add features I didn't ask for.

## Debug

> This command fails: `<command>`. Full output below. Find the root cause before changing anything, tell me what it is, then make the smallest fix.
> ```
> <paste the full error>
> ```

## Review your own work

> Review the diff as a skeptical reviewer. Look for: access control gaps, reentrancy, rounding errors, unchecked inputs, missing tests, and anything you added that I did not ask for. Give findings with file and line.

## Explain before I merge

> Explain what changed in plain English, in under 10 lines, and tell me what you did NOT test.

## Docs

> Write a README for this repo: what it is, how to run it, how it works in a short list, and what its limits are. Do not claim audits, users, or numbers that I haven't given you.
