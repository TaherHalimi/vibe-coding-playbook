# vibe-coding-playbook

A practical guide to building software with an AI coding agent, written from building small web3 projects (tokens, vesting contracts, a wallet dashboard) this way.

"Vibe coding" works best when you stay in charge of the goal and the checks, and let the agent do the typing.

## The workflow

1. **Write the goal in one paragraph.** What it does, who uses it, what "done" means.
2. **Ask for the smallest version first.** One contract, one screen, one script.
3. **Make the agent write tests with the code.** If it can't be tested, it isn't done.
4. **Run everything yourself.** Compile, test, build. Paste real errors back, never a summary of them.
5. **Read the diff before you commit.** Especially anything touching money, keys or permissions.
6. **Commit small.** One working step per commit, so you can always go back.

Details: [workflow.md](workflow.md)

## What's inside

| File | Use it for |
|---|---|
| [workflow.md](workflow.md) | The loop in detail, with a checklist |
| [prompts.md](prompts.md) | Copy-paste prompts for planning, building, debugging, review |
| [CLAUDE.md.template](CLAUDE.md.template) | A starter project-instructions file for Claude Code |
| [web3-safety.md](web3-safety.md) | Rules for smart contract and wallet work with AI |
| [mistakes.md](mistakes.md) | Common failure modes and the fix for each |

## Examples built this way

- [erc20-token-starter](https://github.com/TaherHalimi/erc20-token-starter): capped, pausable ERC-20 with tests
- [token-vesting-vault](https://github.com/TaherHalimi/token-vesting-vault): cliff and linear vesting
- [token-dashboard](https://github.com/TaherHalimi/token-dashboard): read-only wallet dashboard

## License

MIT
