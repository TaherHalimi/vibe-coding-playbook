# Web3 safety rules when using AI

1. **Testnet only until reviewed by a human who knows Solidity.** AI-written contracts can look right and still lose funds. An audit is a separate step, and AI output is not an audit.
2. **Use audited libraries.** Import OpenZeppelin instead of letting the agent write token or access-control logic from scratch.
3. **Never give the agent a real private key.** Use a throwaway key with testnet funds, passed through an environment variable.
4. **Never paste seed phrases anywhere.** Not into prompts, files, issues or chats.
5. **Test every revert path**, not just the happy path: wrong caller, zero values, over the cap, repeated calls.
6. **Check rounding and ordering.** Integer division and "update state before external calls" are where AI code most often slips.
7. **Be honest in the README.** Say "unaudited" and "educational". Don't state TVL, user counts or security claims you can't prove.
8. **Verify deployed addresses yourself** on a block explorer. Never trust an address an agent typed from memory.
9. **Read-only first.** A dashboard that only reads balances is a safe first front end. Add signing later and keep it explicit.
