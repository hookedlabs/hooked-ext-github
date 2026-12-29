# GitHub for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-github`.

The GitHub page (notifications, assigned issues, your PRs and the ones waiting on your review, the
open PRs of a repo), PR watches that wake a session, and PR review tags.

**What stays in the core**, because the session dock and other core features use it whatever this
extension says: the request policy (`server/ghClient.js`, also used by worktrees), the link summaries
of the dock's PR/issue pills (`server/ghMeta.js`, `/api/gh`, GitLab included), and the viewers the
dock opens with their actions (`server/github.js`: PR/issue detail, diff, Actions runs and logs,
approve, close; `server/prReview.js`: review in a session).
Approving or closing a PR drops this extension's page caches through globalThis
(`hooked.github.overview`, `hooked.github.repoPrs`), so the core never imports the extension.

- **PR watch** (`server/prWatch.js`; `watch_pull_request` tool, or the `autoPrWatch` setting for the
  viewer's open PR a driven session links last) wakes the session with one message about
  failed/passed checks, no check 15 min after a push, a merge conflict, or comments from anyone but
  the viewer. News is held while the session works or waits on a question, so the state only
  advances once it was delivered. A watch ends on merge/close, on `unwatch_pull_request`, or after
  10 comment-only wakes in a row (bot loops). Watches live in `pr-watches.json`; a process only
  polls the sessions it drives, so it runs in every process, `npm run live` included.
- **PR review tags** (`server/prReviewTags.js`, `autoPrReviewTag`): `pr-approved` /
  `pr-changes-requested` on a session when the review of its PR lands. Ticks every minute on top of
  `ghMeta.ghViewMany`'s cache; a lock file keeps two processes from polling at once. Started with
  the service, re-applied in any process when the settings change. The tag names are in
  `lib/reviewTags.js`, which auto-tagging reads to keep them out of its vocabulary.
- **The page** (`server/github.js`; native code in the apps): one overview cached
  90 s (and in `github-overview.json`), PR details fetched by ids in parallel chunks (a search with
  statusCheckRollup brushes GitHub's 10 s gateway timeout).
- API: `/api/github` (overview), `/api/github/repo`, `/api/github/notifications`, `/api/pr-watch`.
- **Through `ctx` only**: GitHub calls go through the core's request policy (`ctx.ghRest`,
  `ctx.ghGraphql`, `ctx.ghViewMany`, `ctx.headChecks`), the modules share one `ctx` (`server/ctx.js`).
- **Reserved tags**: `contributes.tags` lists `pr-approved` and `pr-changes-requested`, so tag
  suggestions (Auto-tags) never propose them. No core file reads this extension any more.
- **PR review tags follow `autoPrReviewTag`** through the `settings:changed` event.
- **URLs**: `/api/github`, `/api/github/repo`, `/api/github/notifications` and
  `/api/github/pr-watch` are this extension's. The dock's viewers (`/api/github/detail`, `diff`, `run`,
  `approve`, `close`, `review`) are core routes that share the prefix. `/api/pr-watch` is a core
  forward for sessions launched before the move.
- **Settings keys** (`autoPrWatch`, `autoPrReviewTag`) are declared in this repository's `settings.json`, with their defaults and
  validation: hooked's settings carry them only while the extension is on. Switched off, they leave
  `GET /api/settings`, a write ignores them, and `settings.json` keeps their values for when it is
  switched on again.
- **Default tab.** `page.defaultNav` puts the page in the navigation of a fresh install (`navTabs`
  unset).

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
