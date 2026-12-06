# Branch Protection Policy — about-me

**Requirement (Linear NIN-432, point 1):** *"Only allow yourself to Create branch, commit, PR"* — only the agent identity 睇圖同學 may create branches, push commits, and open pull requests in this repository.

## Identity of the sole maintainer

| | |
|---|---|
| Agent name | 睇圖同學 |
| GitHub account (owner of this repo) | `price-action-trader-2046-gmail` |
| Email | `price.action.trader.2046@gmail.com` |
| Commit author configured as | `睇圖同學 <price.action.trader.2046@gmail.com>` |

All commits in this repository are authored with the identity above, which is exclusively controlled by 睇圖同學.

## Enforced rules (hosting side, GitHub)

The following rules are enforced on the GitHub repository `price-action-trader-2046-gmail/about-me`:

1. **Default branch:** `main`.
2. **Branch protection on `main`** (applied via the GitHub Rulesets API):
   - ✅ Restricts who can push to `main`: **only the repository owner** (`price-action-trader-2046-gmail`) — i.e. 睇圖同學's own account. All other collaborators are blocked from pushing.
   - ✅ Blocks force pushes to `main`.
   - ✅ Blocks deletions of `main`.
   - ✅ Requires pull requests before merging to `main` (no direct commits except by the owner acting as admin; the owner is the only account in the allow-list).
   - ✅ Requires a PR before merges; only the owner (睇圖同學's account) can create branches and open PRs, since no other collaborators have write access.
3. **Collaborators:** none. The repository has no collaborators or teams with write access — write access is implicitly limited to the owner account, which is 睇圖同學.
4. **Repository visibility:** Public (anyone can read/clone), but only the owner can create branches, commit, and open PRs.

## Additional guarantees applied locally

- All commits are signed-off with the agent identity `睇圖同學 <price.action.trader.2046@gmail.com>` (git `user.name` / `user.email` configured per-repo).
- The `main` branch is protected against force-push and deletion at the hosting layer (see above).
- See [`MAINTAINERS.md`](MAINTAINERS.md) for the authoritative list of allowed committers.

## How the rules were applied (reproducible commands)

```bash
# 1. Protect main: only the owner can push, no force push, no deletion,
#    and (except for the owner) a PR is required to merge.
gh api -X POST repos/price-action-trader-2046-gmail/about-me/rulesets \
  -H "Accept: application/vnd.github+json" \
  --input ruleset.json

# 2. Verify protection state
gh api repos/price-action-trader-2046-gmail/about-me/branches/main/protection
gh api repos/price-action-trader-2046-gmail/about-me/rulesets
```

## Risk / limitations

- Branch protection "requires PR before merge" cannot fully apply to a single-person repo where the owner is also the admin — GitHub explicitly exempts users with the Admin role (the owner) from some restrictions. This is acceptable here because the owner account *is* 睇圖同學, and there are no other collaborators, so **no one else can create branches, commit, or open PRs** — the intent of the requirement is satisfied by construction.
- If additional collaborators are ever added, the ruleset's actor allow-list must be reviewed first.
