# Review guide

This file tells a reviewer what to check in a pull request in this repo. Gilmatic Tech Lead reads it before each review. People and local review agents use it too. The shared template is in [gilmatic/init templates/REVIEW.md](https://github.com/gilmatic/init/blob/HEAD/templates/REVIEW.md). Change a copy only in the "Repo notes" section, or where this repo needs a different rule.

## Passes

Do these 3 passes on each pull request:

1. Bugs: the change does what the PR body says. Look for broken behavior, missed edge cases and missed error paths.
2. Security: look for a secret in the diff or in an output, injection, and new access or permissions that the ticket does not ask for.
3. Compliance: the change matches the linked Linear ticket, and the `spec.md` and `plan.md` of that ticket in `docs/changes/<TICKET>/`. It follows `AGENTS.md`. It has no work outside the ticket and the plan.

## Spec and plan PRs

The [change loop](https://github.com/gilmatic/init/blob/HEAD/docs/sdlc.md) sets which PRs need a spec and a plan.

- A PR that adds only a `spec.md` or a `plan.md`: post a COMMENT review with the findings. Do not approve it. Gil merges it.
- A code PR with no `spec.md` and no `plan.md` for its ticket, in the PR or on the base branch: post REQUEST_CHANGES.

## Severity

- Important: a finding that breaks behavior, leaks data or breaks a policy. An important finding blocks the approval.
- Nit: style, naming or wording. A nit does not block the approval.

Report at most 5 nits.

## Skip

- Generated files. See "Repo notes".
- Anything that CI already checks. See "Repo notes".

## Repeat findings

When a review flags the same mistake for the second time, the fix goes in the `AGENTS.md` of this repo, so that agents stop making it. The review names the finding and the 2 pull requests.

## Repo notes

- CI checks: the `ci` job runs `tofu fmt -check -recursive`. CI does not run `tofu validate`, because the modules come from the private `zeroish/tofu-modules` repo and CI has no token.
- Generated files: none.
- This repo is public. Flag each account detail, internal name or credential in a change.
- The config creates real resources in `zeroish-prod`. Gil runs `tofu apply` and `tofu destroy`. A change to the account ID, the provider or the resources is important.
