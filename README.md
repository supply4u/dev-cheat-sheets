# Developer cheat sheets

Short, practical references for the things I kept looking up. Plain Markdown, so you can read them here, copy them into your own notes, or search them with `grep`.

| Sheet | What's in it |
| --- | --- |
| [Git](git.md) | Undo, branches, stash, history and recovery |
| [chmod](chmod.md) | Octal and symbolic modes, and which one to use |
| [Cron](cron.md) | Common schedules and the mistakes that stop jobs running |
| [HTTP status codes](http-status-codes.md) | What each code means and which one to return |
| [TypeScript](typescript.md) | Utility types, narrowing, discriminated unions, and `satisfies` |
| [Zod](zod.md) | Schemas, `z.infer`, `safeParse`, and `optional` vs `nullable` |

## Quick answers

| I want to... | Use |
| --- | --- |
| Undo my last commit but keep the changes | `git reset HEAD~1` |
| Get back a commit I lost | `git reflog`, then `git branch rescue <hash>` |
| Fix "unprotected private key file" | `chmod 600 ~/.ssh/id_ed25519` |
| Run a job at 9:00 on weekdays | `0 9 * * 1-5` |
| Reject a request with no valid login | `401`, not `403` |

## Corrections

Found a mistake, or something missing? Open an issue or a pull request.

## About

I also make [DevArmory](https://devarmory.org/), a free set of developer tools that run in your browser. It has a [cron explainer](https://devarmory.org/cron-explainer/), a [chmod calculator](https://devarmory.org/chmod-calculator/) and a [status code lookup](https://devarmory.org/http-status-codes/) to go with these sheets. The site is paid for by ads.

## License

[MIT](LICENSE)
