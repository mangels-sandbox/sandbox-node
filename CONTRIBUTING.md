angels.jover@gmail.com# Contributing to sandbox-node

Thanks for your interest in contributing! This guide explains how ideas become features and how to
get your work merged.

> **Found a security vulnerability?** Do **not** open an issue. Follow [SECURITY.md](SECURITY.md).

## How features move through the project

```
Idea (Discussion) → Accepted (Issue) → Ready → In progress (PR) → Released
```

1. **Share an idea** in [Discussions → Ideas](https://github.com/mangels-sandbox/sandbox-node/discussions/categories/ideas).
   Describe the problem first, then your proposed solution. Others can upvote and discuss.
2. **Maintainers review ideas** every week. Ideas that fit the [roadmap](ROADMAP.md) are turned
   into issues labelled `type:feature`. Large or cross-cutting changes need an RFC
   (see [GOVERNANCE-FEATURES.md](GOVERNANCE-FEATURES.md)).
3. **Pick up work.** Issues labelled `status:ready` are open for contributors. New here? Look for
   `good first issue` or `help wanted`. Comment on the issue before you start so we can assign it
   and avoid duplicate work.
4. **Open a pull request** that references the issue (`Closes #123`). Fill in the PR template.
5. **Review and release.** A maintainer reviews, and merged work ships in the next milestone release.

## Reporting bugs

Use the **Bug report** form. Search existing issues first. If the bug could let someone access data,
bypass authentication, or run code, treat it as a security issue and use [SECURITY.md](SECURITY.md).

## Labels you will see

| Label | Meaning |
| --- | --- |
| `type:feature` / `type:bug` / `type:docs` | What kind of work it is |
| `area:*` | Which part of the codebase |
| `status:needs-triage` | Not yet reviewed by a maintainer |
| `status:needs-design` | Agreed in principle; approach still being discussed |
| `status:ready` | Clear enough to start; open for contributors |
| `status:blocked` | Waiting on something else |
| `good first issue` | Small, well-scoped, good for newcomers |
| `help wanted` | Maintainers would welcome outside help |

## Development setup

This is a practice project; there is nothing to install. Pretend the commands `init`, `run` and `status` exist.

## Code of conduct

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).
