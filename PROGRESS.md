# PROGRESS — AM32 Configurator (Holmes Hobbies fork)

## 2026-09-01 — outage triage + deployment de-rot (uncommitted; HEAD `ff03e03`)

### Symptom
`https://holmes.am32.ca/` returned `404 page not found` as `text/plain` with
`x-content-type-options: nosniff` — Traefik's own 404, not Nuxt's. No router
matched the host, i.e. our container was not running. `am32.ca` (same IP,
`138.199.169.142`) served fine, so DNS, host and proxy were all healthy.
Our repo had not changed since 2026-06-01.

### What upstream changed (fork point `9acfce6`, 2026-03-02)
- `e3b8480` (2026-08-23) removed `yarn set version berry` from the Dockerfile.
  Commit message: it "defeated the packageManager pin and needed the network …
  **already applied as a local modification on the deployment host**". Our
  Dockerfile still had that line.
- `ffdb40e` (2026-08-27) retired the S3/Versity gateway entirely; files now come
  from a folder on the host and a public HTTP API. Our `MINIO_*` credentials
  and the buckets behind them are gone.
- `node:lts` (our unpinned base image) moved to Node 24.20.0 on 2026-08-27.
- `@nuxt/content@3.16.0` published 2026-08-27; we had `"latest"`.

### What was verified, and what was not
- **Verified**: the app builds fine with today's floating dependencies, on both
  Node 20.20.2 and Node 24.20.0. The initial hypothesis — that dependency drift
  broke the Docker build — is **wrong**, and was retracted.
- **Verified**: `yarn.lock` was a **Yarn 1** lockfile while `packageManager`
  declared `yarn@4.12.0`. Every build re-resolved all 1,676 packages from the
  registry. Nothing was ever pinned.
- **Verified**: `yarn install --immutable` failed against the committed lockfile.
- **Not verified**: why the container stopped. Leading explanation is that no
  service in `docker-compose.yml` had a `restart:` policy, so a host reboot or
  docker restart would strand it permanently. Settling this needs host access.

### Changes made
Build reproducibility:
- `docker/Dockerfile`: `node:lts` → `node:24-bookworm`; dropped
  `yarn set version berry`; `yarn install` → `yarn install --immutable`; added
  `CI`, `YARN_ENABLE_INLINE_BUILDS`, `COREPACK_ENABLE_DOWNLOAD_PROMPT`.
- `yarn.lock` regenerated in Yarn 4 format (`__metadata: version: 8`).
- Pinned `@nuxt/content` `3.16.0` and `vite-plugin-checker` `0.14.5` (were `latest`).
- `.yarn/install-state.gz` untracked and added to `.gitignore` / `.dockerignore`.
- `docker-compose.yml`: added `restart: unless-stopped`; removed the redis
  services, `redis-net`, and `env_file: stack.env` (a missing stack.env makes
  `docker compose up` fail outright); defaults changed to `PREFIX=holmes-` /
  `DOMAIN=holmes.am32.ca` so the stack cannot claim the main am32.ca site.

Storage replacement (S3 → am32.ca public API):
- `server/api/files.ts` rewritten to proxy `am32.ca/api/files`, absolutising the
  site-relative URLs it returns. Response shape unchanged.
- `server/routes/eeprom.ts`, `server/api/eeprom/[name].ts` rewritten as proxies.
  Both needed explicit return types — the upstream paths match our own route
  paths, which sends Nitro's typed-route inference in a circle (TS7022/TS2321).
- Deleted `composables/useMinio.ts`, `server/plugins/storage.ts`, `run.ts`,
  `src/fetch-and-upload-releases.ts`; dropped `minio`, `ioredis`, `octokit` and
  the broken `upload:files` script.
- `nuxt.config.ts`: `runtimeConfig.redis` → `runtimeConfig.filesOrigin`.

### Verification performed (local, macOS arm64, Node 24.20.0)
- `yarn install --immutable` → exit 0 against the regenerated lockfile.
- `yarn build` → exit 0. eslint clean on all changed files.
- Built server booted; `/` → 302 `/configurator`; `/configurator` → 200.
- `/api/files?prereleases` → 5 sections with absolute am32.ca URLs;
  `?filter=tools` forwarded correctly; `/eeprom` → 200 JSON (15,847 bytes).
- Customizations intact: `/download` 200, `/downloads/TrailLink.apk` 200
  (26,329,728 bytes).
- **Not** run: an actual `docker build` (local docker daemon is stopped, and the
  x86 colima profile would emulate). The Dockerfile's install/build steps are
  what was verified natively.

### Next
Holmes commits + pushes; the AM32 host maintainer runs
`git pull && docker compose up -d --build` in our stack directory. No new env
vars, volumes or secrets required.

## 2026-09-01 10:26 CDT — deployment fix pushed

- Ran `workspace/push-am32-configurator.sh`; all preflight guards passed.
- Pushed 3 commits: `047edf9`, `2134c6f`, `874b3f0`.
- Verified `origin/master` matches local HEAD `874b3f0`; remote URL remained clean.
- Site still requires the AM32 host maintainer to run
  `git pull && docker compose up -d --build`; pushing alone does not deploy.

## 2026-09-01 15:32Z — site recovered, no maintainer needed

Pushed `8509a9e`..`874b3f0` at 15:05Z. By 15:32Z `holmes.am32.ca` was serving
again. Nobody touched the host.

**This corrects a wrong conclusion from the triage above.** I checked both repos
for CI, found only a protocol test matrix upstream and no `.github` at all in
this fork, and concluded there was no automation and that every deploy needed a
human on the AM32 box. Wrong: the automation lives *on their host*, where it is
invisible from the repos. Holmes knew it rebuilt about once a minute. Looking
for CI in the repo is not the same as looking for deployment automation.

What the recovery does confirm:
- The new Dockerfile builds on the host — `node:24-bookworm`, `corepack` without
  `yarn set version berry`, `yarn install --immutable` against the regenerated
  Yarn 4 lockfile. Previously only verified natively on macOS arm64.
- The S3 replacement works in production: `/api/files?prereleases` returns all
  five sections with absolute am32.ca URLs, `/eeprom` returns the schema.
- Our customizations survive: `/` redirects to `/configurator`, the TrailLink
  APK serves at 26,329,728 bytes.

It also sharpens the root cause. The poller must be gated on new commits — an
unconditional `docker compose up -d --build` would have restarted the stopped
container weeks ago. So the container stopped for some reason we still cannot
see, and then stayed stopped because no commit ever landed to trigger a
rebuild. `restart: unless-stopped` now covers reboots; a crash with no pending
commits could still strand it silently.

The drafted ask to the maintainer (`workspace/am32-maintainer-ask.md`) was not
sent and is not needed.

## 2026-11-06 — history rewrite (author name)

Every commit authored or committed as "Holmes Hob Bot" (both e-mail forms) now shows
"John Holmes <holmeshobbot@holmeshobbies.com>". Done with `git filter-repo --mailmap` on a
mirror, then a force-push of `master` and `patch-1` with `--force-with-lease`. File trees
are identical (master tree `6acfc7d`); only commit IDs changed: master `1da5156` → `4383b67`,
patch-1 `ac02452` → `2399b5a`. Commit IDs quoted in these notes were mapped to the new ones
(`19bf09d`→`047edf9`, `06bb324`→`2134c6f`, `07a73b8`→`ff03e03`, `12ec3bf`→`8509a9e`,
`8097380`→`874b3f0`). Any other clone must be re-synced (`git fetch` + `git reset` to
`origin/master`); this one was. holmes.am32.ca answered 302 → /configurator → 200 afterwards.
Old IDs may still resolve on GitHub until its cleanup runs.

## 2026-11-13 — doc cleanup (docs only, no git change)
- Checked: master `4383b67` = origin/master. `047edf9` and `2134c6f` are post-rewrite IDs on master (`git branch
  --contains`), so RESTART's references stand; added a HEAD line to RESTART.
- PROJECT.md Next Step 1 (commit/push/rebuild the fix) marked DONE (2026-09-01 entries); Next Step 2 notes the
  restart policy already in docker-compose.yml. `package-lock.json` is still tracked (Next Step 3 open).
- Working tree already carried uncommitted doc edits to PROGRESS.md / RESTART.md (ID mapping, 11-06 entry) before
  this pass; left uncommitted. Nothing pushed (push = production deploy).

## 2026-11-30 — doc layout (docs only, not pushed)
- RESTART.md brought to fixed sections (TL;DR, Not proven, Ready for
  Holmes, Next step, Orientation); "How this deploys" kept as its own section, with the deployment notes under
  it. Follow-ups sorted under TL;DR / Ready for Holmes, as written. Found: local master `366da8f` is one docs
  commit ahead of `origin/master` `4383b67` (no fetch).
- Moved out of RESTART.md, as written (the 09-01 recovery check, already in the 09-01 entries above):

Verified live after recovery
`/` 302 → `/configurator` · `/configurator`, `/downloads`, `/download`
all 200 · `/api/files?prereleases` returns 5 sections with absolute
am32.ca URLs · `/eeprom` 200 (15,847 bytes) · TrailLink APK 26,329,728 bytes
with the correct APK content-type.

- PROJECT.md untouched. No docs/ folder here.
- Next: unchanged (RESTART.md "Next step").

## 2026-12-05 — connect fix for old F031 bootloaders (commit `e087f11`)
- Report (Holmes): a CrawlMaster HV put back on stock 1.88 would not connect on the site until the desktop
  configurators had been used on it first; not the first unit to need that.
- Found: the ESC's app area and settings page were byte-identical before and after that routine, so nothing on
  the ESC changes. `Direct.init()` first sets the address to `eepromOffset - 32` (firmware name, 0x7BE0 on the
  F031). The old bootloader (ID `34 37 31 64 1F 06 06 01 30`) refuses that until the settings page (0x7C00) has
  been read once in the same bootloader session; `init()` then returned nothing and the connect gave up.
  Measured on the unit: 0x7BE0 refused twice, 4 bytes read at 0x7C00, 0x7BE0 accepted. The state resets when
  the bootloader is re-entered.
- Change: on a refused name address, `init()` sets the address to `eepromOffset`, reads 4 bytes, and asks
  again. Bootloaders that accept the first request take the same path as before.
- Verified: eslint on the file (0 errors), `nuxt build` under Node 22.22.0 (the local node_modules were built
  for Node 22; Node 20 fails on better-sqlite3, unrelated). NOT verified: a browser connect to a real ESC.
- Why two desktop configurators seemed to be needed is not explained; one settings read should be enough.
- Next: Holmes tries the live site on an old-bootloader unit straight after a power cycle.
