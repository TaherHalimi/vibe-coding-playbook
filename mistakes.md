# Common mistakes and fixes

| Mistake | Fix |
|---|---|
| Asking for a whole app in one prompt | Ask for a plan, then one slice at a time |
| Trusting "it should work" | Run the tests and build yourself |
| Pasting a summary of an error | Paste the full output |
| Letting the agent add extras | Say "only what I asked", and review the diff for additions |
| No tests, so every change is a gamble | Require tests in the same change |
| Huge commits | Commit after each working slice |
| Outdated API from the model's memory | Check the installed version's docs; version mismatches (for example ethers v5 vs v6, wagmi major versions) are a common cause of errors |
| Secrets in the repo | Environment variables plus `.gitignore`; search history before publishing |
| README claims you can't back up | Describe what exists and what is untested |
| Agent loops on the same failing fix | Stop, ask for the root cause in plain words, then change approach |
