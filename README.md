# GitHub for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-github`.

The GitHub page (notifications, assigned issues, your PRs and the ones waiting on your review, the
open PRs of a repo), PR watches that wake a session, and PR review tags.

- **PR watch**: a session that opened or pushed to a PR is woken when checks fail or pass, no
  check has reported 15 minutes after a push, a merge conflict appears, or someone else comments
  (`watch_pull_request`, or automatically with the PR watch setting).
- **PR review tags**: `pr-approved` / `pr-changes-requested` on a session when the review of its PR
  lands.

The pills of the session dock and the PR viewers stay in hooked, with or without this extension.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci
HOOKED_CHECKOUT=../hooked npm test   # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with its dependencies (`npm ci`): some tests
drive hooked's own modules (its extension context, auth, settings), the way the extension runs.
Both default to a folder next to this one.

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
