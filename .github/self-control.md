# Self-control

Open checks that outlive a working session: things to look at later, decisions
that are waiting, and follow-ups that still need an issue. Each item says when
to look, what proves it and what to do if it fails. An item is removed once it
is proven or moved into an issue; a release adds the checks it leaves open
([AGENTS.md](../AGENTS.md#7-self-control-and-cleanup)).

## Watch

### The infrastructure of octopot/indexit and octomation/maintainer

The workflows, hooks, release helpers, tools module, Makefile and docs site
come from those two repositories, adapted to two binaries and no agent skill.

- [ ] **When an advisory gets a fixed version**: `tools` fails on
  GO-2026-6225 and GO-2026-5932, which have none (`Fixed in: N/A`), so the
  workflow is red on `main`. Look at its last run before the next release;
  once one of them names a fixed version, update that module in `tools/`.
- [ ] **On the first Nextra release after 4.6.1** (shuding/nextra#4990): move
  the `nextra-theme-docs` override in `docs/package.json` to zod 4.6.6 or
  later, or drop it, and drop the katex and minimatch overrides its own
  ranges cover. Proven when `npm audit` in `docs/` is clean and the site
  builds.

Overrides in `docs/package.json`:

| Package | Override | Why |
| --- | --- | --- |
| katex | `^0.18.2` | advisories below 0.18.2; Nextra and mermaid ask for 0.16 |
| minimatch | `^11.0.1` | advisories below 11.0.1; Nextra → ts-morph asks for 10 |
| zod | `4.1.12` under `nextra-theme-docs` | **kept vulnerable on purpose**: newer zod breaks Nextra 4.6.1 (shuding/nextra#5036). It validates the repository's own config at build time only; the alert (GHSA-mrhx-c7xc-m3w5) is dismissed as a tolerable risk |
| @xmldom/xmldom | `^0.9.12` under `speech-rule-engine@4.1.4` | advisories of the version speech-rule-engine asks for |

- [ ] **After the push**: `gh workflow run cd.yml -f reason="snapshot"` on
  `main` builds a snapshot of both binaries and publishes nothing.

### v0.2.0

- [ ] **Before each release, until [PUL-12](issues/PUL-12.md) ships**: no
  workflow runs `make test-browser`, so the grid of the page and flow mode
  are checked by hand on the candidate commit, as AGENTS.md says. Remove
  this item once a workflow runs it.
- [ ] **From February 20, 2027**: the first skips of November 2026 end.
  When a list still has such a repository, it is on the page again, and
  **Show hidden** no longer lists it. If it stays hidden, file a bug
  against the snooze of a seen mark.

### v0.2.1

- [ ] **The morning after `/bookmark-it` turns the queue into notes**:
  `pulsectl bookmarks` prints only the interest without a note, so the
  repositories that got a note leave it, and `/queue/` is shorter by the
  same ones. If a noted repository stays, check that its note names it in
  `url` or `aliases`; if it does, file a bug against the export of pending
  bookmarks.

## Checks by occasion

Not open work: what to check each time the occasion comes.

### After Dependabot fails or a security alert opens

A security update of a transitive dependency of `docs/` fails with
`security_update_not_possible` when its parent pins an older range.

- [ ] **Lift it with `overrides`** in `docs/package.json`, then `npm install`
  and `npm audit` in `docs/`, and build the site. Proven when `npm ls <name>`
  shows the patched version and the site builds; add a row to the table of
  overrides above.
- [ ] **When an override cannot be lifted** (the site breaks), dismiss the
  alert as a tolerable risk with the reason and the upstream issue, and say
  so in the table.
