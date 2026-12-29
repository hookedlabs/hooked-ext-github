# AGENTS.md for GitHub

This repository is the `github` extension of [hooked](https://github.com/hookedlabs/hooked). hooked installs it from git and loads it at runtime, with no rebuild and no restart. What it does for a user is in [README.md](README.md); this file is for whoever changes it.

<!-- common:start — the same block in every hookedlabs extension; change it everywhere at once -->
## Contributing

- **Never push to `main`.** Everything lands through a pull request.
- Write all code in English: identifiers, comments, commit messages.
- A PR body is a plain list of the user-visible changes, one line each. Leave out implementation
  details: the diff already shows them.

## Rules every extension follows

The contract (`extension.json`, `ctx`, `tools.cjs`, `settings.json`, `contributes`, declarative
views) is hooked's [docs/extensions.md](https://github.com/hookedlabs/hooked/blob/main/docs/extensions.md).
Read the part you touch before changing it.

- **Import only `node:` modules and the extension's own files.** hooked refuses any other import
  and installs no dependencies: a library is copied into the extension. `devDependencies` are for
  the tests only.
- **Server code reaches hooked through `ctx` only**, never by importing one of hooked's files.
- **The extension runs inside the hooked service**, with access to every session and to the disk.
  Keep background work cheap, and make `stop()` undo what `start()` did.
- **Loops that launch sessions or processes run only in the service** (`ctx.service`), never in a
  dev server next to it.
- **Never mutate `process.env`**: the sessions the service resumes would inherit it.
- Keep the extension's data in its own folder under `ctx.hookedDir`.
- A page is a declarative view (`desktop.view`). Native UI needs code in hooked's apps, which an
  extension cannot bring (see "Code that lives in hooked" below).
- **Settings keys never move** once released. `settings.json` declares them; hooked keeps their
  values on disk while the extension is off or uninstalled.
- **Tools are part of every session's prompt prefix.** A tool's name, description, schema and place
  (`after`), and the text of `instructions(settings)`, stay byte for byte the same: any change costs
  every session launched or resumed afterwards one re-cache. Change them only on purpose, and say so
  in the PR.

## Check and release

```bash
npm test                                  # the tests
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

`HOOKED_CHECKOUT` is a clone of hookedlabs/hooked with `npm ci` done; the check only uses temporary
folders. Where the tests drive hooked's own modules, `npm test` needs it too: the README's Develop
section gives the exact commands. CI runs both on every pull request, and every Monday against hooked's `main`: a red Monday
run means hooked changed under the extension.

A release is a tag `vX.Y.Z` on `main`, with the same `version` in `extension.json`. hooked installs
the newest tag that is not a pre-release (`v2.0.0-rc.1` is one).
<!-- common:end -->

## Code that lives in hooked

The session dock and other core features use these whatever this extension says, so they stay in
hookedlabs/hooked:

- the request policy (`server/ghClient.js`, also used by worktrees), reached here through
  `ctx.ghRest`, `ctx.ghGraphql`, `ctx.ghViewMany`, `ctx.headChecks`; never call `gh` or GitHub
  directly;
- the link summaries of the dock's PR/issue pills (`server/ghMeta.js`, `/api/gh`, GitLab included);
- the viewers the dock opens and their actions (`server/github.js`: detail, diff, Actions runs and
  logs, approve, close; `server/prReview.js`: review in a session). Their routes
  (`/api/github/detail`, `diff`, `run`, `approve`, `close`, `review`) share this extension's prefix;
- the native GitHub page and settings section (`desktop/src/view/pages.rs`,
  `desktop/src/view/settings.rs`, `desktop/src/ghwatch.rs`, and hookedlabs/hooked-android);
- `/api/pr-watch`, a core forward for sessions launched before the move.

Approving or closing a PR drops this extension's page caches through `globalThis`
(`hooked.github.overview`, `hooked.github.repoPrs`), so the core never imports the extension: keep
those keys.

## Rules and traps

- **PR watch** (`server/prWatch.js`; `watch_pull_request`, or `autoPrWatch` for the viewer's open
  PR a driven session links last) wakes the session with one message about failed/passed checks, no
  check 15 min after a push, a merge conflict, or comments from anyone but the viewer. News is held
  while the session works or waits on a question, so the state only advances once it was delivered.
  A watch ends on merge/close, on `unwatch_pull_request`, or after 10 comment-only wakes in a row
  (bot loops). Watches live in `pr-watches.json`. A process only polls the sessions it drives, so
  it runs in every process, `npm run live` included.
- **PR review tags** (`server/prReviewTags.js`, `autoPrReviewTag`): `pr-approved` /
  `pr-changes-requested` when the review of a session's PR lands. Ticks every minute on top of
  `ghViewMany`'s cache; a lock file keeps two processes from polling at once. Started with the
  service, re-applied in any process on `settings:changed`.
- **Reserved tags**: the names are in `lib/reviewTags.js`, and `contributes.tags` lists them so
  Auto-tags never proposes them.
- **The page** (`server/github.js`): one overview cached 90 s (and in `github-overview.json`), PR
  details fetched by ids in parallel chunks: a search with `statusCheckRollup` brushes GitHub's 10 s
  gateway timeout.
- The modules share one `ctx` (`server/ctx.js`).
- API: `/api/github` (overview), `/api/github/repo`, `/api/github/notifications`,
  `/api/github/pr-watch`.
- Settings keys `autoPrWatch` and `autoPrReviewTag` never moved.
- `page.defaultNav` puts the page in the navigation of a fresh install (`navTabs` unset).
