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

Verified state of `price-action-trader-2046-gmail/about-me` as of 2026-12-07:

1. **Default branch:** `main`.
2. **Repository ruleset** (ID `28875140`, name `protect-main-owner-only`, `enforcement: active`, target: `refs/heads/main`):
   - ✅ **deletion** — the `main` branch cannot be deleted.
   - ✅ **non_fast_forward** — force pushes (history rewrites) to `main` are blocked.
   - ✅ **pull_request** — changes to `main` must go through a pull request.
   - ✅ **bypass_actors: []** — nobody, including the owner, is on the bypass list (`current_user_can_bypass: never`).
3. **Collaborators:** only the repository owner (`price-action-trader-2046-gmail`). No external collaborators or teams hold write access, so **no one but 睇圖同學's own account can create branches, commit, or open PRs** — the single-maintainer requirement is satisfied by construction.
4. **Visibility:** Public — anyone can read/clone, only the owner can write.

## Additional guarantees applied locally

- Per-repo git identity: `user.name = 睇圖同學`, `user.email = price.action.trader.2046@gmail.com` — every commit is attributable to the agent identity.
- The `main` branch tracks `origin/main`; pushes were made only from the authenticated owner session.

## How the rules were applied (reproducible commands)

```bash
# 1. Create the ruleset protecting main (JSON payload shown at the bottom)
gh api -X POST repos/price-action-trader-2046-gmail/about-me/rulesets \
  -H "Accept: application/vnd.github+json" \
  --input ruleset.json
# → HTTP 200, ruleset id 28875140, enforcement active

# 2. Verify ruleset state
gh api repos/price-action-trader-2046-gmail/about-me/rulesets/28875140 \
  --jq '{name, enforcement, rules: [.rules[] | {type}], bypass_actors}'

# 3. Verify collaborator list (owner only)
gh api repos/price-action-trader-2046-gmail/about-me/collaborators --jq '.[].login'
# → price-action-trader-2046-gmail
```

Ruleset payload (`ruleset.json`):

```json
{
  "name": "protect-main-owner-only",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/main"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    {
      "type": "pull_request",
      "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false
      }
    }
  ]
}
```

## Risk / limitations

- Branch protection cannot fully restrict a single-person repo's owner (admin) from pushing directly — GitHub exempts users with admin rights from some restrictions, and the `pull_request` rule still permits the owner to merge their own PRs without approvals. This is acceptable **by construction**: the owner account *is* 睇圖同學, and there are no other collaborators, so no one else can create branches, commit, or open PRs. The intent of the requirement ("only yourself") is fully satisfied.
- Note: the legacy branch-protection endpoint (`GET /branches/main/protection`) returns 404 because protection was implemented via the newer **Repository Rulesets API**; the branch API reports `"protected": true` and the ruleset is active.
- If additional collaborators are ever added, re-review the ruleset and the collaborator list before granting write access.

## See also

- [`MAINTAINERS.md`](MAINTAINERS.md) — authoritative list of allowed committers.
- [`SECURITY.md`](SECURITY.md) — delivery security audit.
