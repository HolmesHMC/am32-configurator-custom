# RESTART — AM32 Configurator (holmes.am32.ca)

## TL;DR
Site is **UP** again as of 2026-09-01 15:32Z. It had been dead for weeks:
Traefik had no router for the host, so everything 404'd at the proxy while
`am32.ca` on the same IP (138.199.169.142) stayed fine.

Fix is live on `origin/master` — `047edf9` (retired am32.ca S3 backend replaced
with its public HTTP API) and `2134c6f` (build pinned, `restart: unless-stopped`
added). The AM32 host rebuilt on its own within ~25 min of the push. No
maintainer was involved, and none is needed.
- HEAD (checked 2026-11-13): master `4383b67` = origin/master. History rewritten 11-06 (Hob Bot → John Holmes);
  IDs in these notes are the post-rewrite ones (047edf9 / 2134c6f are on master).
- Fork is ~6 months behind `am32-firmware/am32-configurator`. Do not blind-merge:
  upstream added Prisma + MariaDB and rewrote the 4-way protocol layer.

## How this deploys — read before pushing
The AM32 host polls this repo and rebuilds roughly **once a minute**, so
**pushing to `master` is deploying to production.** Do not push half-finished
work to `master`.

The poller is gated on *new commits*, not an unconditional `up -d --build` —
an unconditional one would have restarted the stopped container by itself and
it never did. That is why the site sat dead from late August: nothing was
pushed, so nothing rebuilt. `restart: unless-stopped` now covers the reboot
case, but a crash with no commits pending can still strand it silently.
A failed build on the host is invisible to us. Always verify locally first:
`corepack yarn install --immutable && corepack yarn build`.

`docker-compose.yml` no longer references `stack.env`, redis or minio. Defaults
are `PREFIX=holmes-` / `DOMAIN=holmes.am32.ca` (upstream's `""` / `am32.ca`
would collide with the main site); a host-side `.env` still overrides both.

## Not proven
- Why the container stopped in August 2026 (PROGRESS.md 2026-09-01: needs host access).
- The HEAD line above is the 11-13 check. On 11-30 local master is `366da8f`, one docs commit ahead of the local `origin/master` ref `4383b67`; the remote was not fetched.

## Ready for Holmes
- Every push (a push to `master` deploys to production, see above).
- `package-lock.json` (npm) is still committed next to `yarn.lock`: inert for Docker; recommend deleting.
- Power-cut-safe flash order (idea, 2026-11-02): blank the first app page, write the rest, write the vector page last, so an interrupted flash stays in the bootloader. In the TrailLink app (`am32WritePlan`, protocol 3+ bootloaders only). Not found by keyword here; check the official configurator, then propose upstream (write-up or PR) once a real power cut mid-flash passes on the bench. Public repo: Holmes approves first.

## Next step
Nothing urgent — the site is healthy. Open items are in PROJECT.md; the next
real piece of work is porting the Inrunner/Outrunner/Micro presets to the
TrailLink phone app.

## Orientation
PROJECT.md reference (architecture, constants, rules, next steps) · PROGRESS.md log
