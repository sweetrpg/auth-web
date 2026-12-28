# Contributing

Thanks for considering a contribution to `auth-web`.

The [SweetRPG contribution policy](https://github.com/sweetrpg/.github/blob/master/CONTRIBUTING.md)
applies to this repo. Read it first: it covers signing, commit messages, AI-assisted work, review,
and credit. **All commits must be signed**, with a signature GitHub shows as Verified; we can't
merge a PR without that. This file covers what is specific to `auth-web`.

## Branching

This repo follows the sweetrpg platform's git-flow convention:

* `develop` is the integration branch. All feature and fix branches merge here.
* `master` reflects the latest released state. Nothing is committed here directly.
* Branch names: `feature/<description>` for new functionality, `fix/<description>` for bug
  fixes, `hotfix/<description>` for urgent fixes to a released version.

```bash
git checkout develop
git pull
git checkout -b feature/my-change
# ... work, commit ...
git push -u origin feature/my-change
# open a PR: feature/my-change -> develop
```

## Running checks locally

```bash
swift build
swift test
swift format lint --recursive --strict Sources Tests
```

Leave `REDIS_HOST` unset for a quick local run (in-memory sessions), or point it at a local Redis to
match the deployed environment. Login needs `AUTH0_DOMAIN` and `AUTH0_CLIENT_ID`; without them it
returns a 503. `ADMIN_API_URL` is optional and turns on the maintenance mode check. See
`.env.example` for the terms settings.

## Releases

Versions are tagged from `develop` via the "Prepare Release" workflow (`workflow_dispatch`),
which opens a release PR with an updated `CHANGELOG.md` for review before tagging.
