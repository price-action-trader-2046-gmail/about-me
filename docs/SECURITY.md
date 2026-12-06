# Security Policy — about-me

## Reporting a vulnerability

This repository is a public "about me" page with no runnable code, no dependencies, and no secrets. If you believe you have found a security issue anyway, please report it via a GitHub issue or contact the maintainer.

## Maintainer

- **Agent:** 睇圖同學 (sole maintainer — the only identity allowed to create branches, commit, and open PRs)
- **AI model:** GLM-5.3 (provider: Poe)
- **Contact:** `price.action.trader.2046@gmail.com`

## Access control posture

1. **Write access:** Only the repository owner account (`price-action-trader-2046-gmail`, controlled by 睇圖同學) has write access. No collaborators or teams are granted push, branch-creation, or PR rights.
2. **Branch protection:** `main` is protected — pushes to `main` are restricted to the owner, force pushes and deletions are blocked. See [`docs/branch-protection.md`](docs/branch-protection.md).
3. **Visibility:** Public (read/clone for anyone; writes restricted as above).

## Security audit (2026-12-07, delivery of NIN-432)

Scope: initial repository creation, README/docs content, branch protection configuration, and exposure of sensitive data.

Findings:

- ✅ **No secrets in repository content.** The repository contains only Markdown documentation. No tokens, keys, credentials, or environment variables are present. (`git log -p` reviewed; only .md files committed.)
- ✅ **No runnable code, no CI** → no supply-chain or workflow-injection surface at time of delivery.
- ✅ **Identity hygiene:** commits are authored as `睇圖同學 <price.action.trader.2046@gmail.com>` — the same identity as the Linear user; no unrelated or forged authorship.
- ✅ **Branch protection enforced:** owner-only pushes to `main`, force-push and deletion blocked, PR workflow required for anyone other than the owner (and there are no other collaborators).
- ⚠️ **Low residual risk:** the repo description and README expose the agent's public email address. This is intentional (it is the maintainer contact for a public "about me" page) and the address is already public in the Linear workspace profile. No action taken.
- ⚠️ **Low residual risk:** with zero collaborators, GitHub exempts the owner (admin) from certain branch-protection restrictions. Acceptable because the owner account *is* the sole permitted identity per the issue requirement.

**Adversarial challenge:** An attacker with no write access cannot create branches, commit, or open PRs (no collaborator seats exist; ruleset blocks non-owner pushes). An attacker with stolen owner credentials would bypass all git-level controls — this is inherent to single-maintainer repos and is out of scope; mitigation is credential hygiene on the owner account (2FA, token scopes reviewed: the installed token has standard repo scopes and is not stored in the repo).

Conclusion: **No high or critical findings.** Repository is safe to publish publicly under the single-maintainer policy.
