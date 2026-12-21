# Qonnectra Documentation

The website and the user manual of Qonnectra, an open-source network
documentation for municipal infrastructure by Geodock GmbH and plan[neo] GmbH.
Built with [VitePress](https://vitepress.dev/).

- Website: <https://qonnectra.de>
- Preview of `main`: <https://geodock-gmbh.github.io/Qonnectra-docs/branch-main/>
- App: <https://github.com/Geodock-GmbH/Qonnectra>

The manual is written in German. Everything else in this repository (code,
comments, commit messages) is English.

## Getting started

### GitHub Codespaces

Open the repository in a codespace ("Code" → "Codespaces" → "Create codespace
on main"). The `.devcontainer` configuration installs Node.js 24 and pnpm,
runs `pnpm install` and starts `pnpm dev`; port 5173 is forwarded to the
browser.

A codespace is enough for writing text. Producing screenshots needs Docker
and the local app instance, see [Screenshots and videos](#screenshots-and-videos).

### Local

Requirements: Node.js 24 and pnpm 10 (both pinned in `package.json`).

```bash
pnpm install
pnpm dev        # http://localhost:5173
pnpm build      # static site in .vitepress/dist
pnpm preview    # serve the build
```

## Repository layout

```
.
├── index.md, services/, contact/,   landing page
│   imprint/, privacy/
├── manual/                          the manual
│   ├── index.md                     start page
│   ├── teil-a-anwenderhandbuch/     part A, chapters 1–18: the web application
│   ├── teil-b-betrieb-admin-qgis/   part B, chapters 19–28: operation, administration, QGIS
│   └── teil-c-entwicklungs-systemdokumentation/
│                                    part C, chapters 29–36: development and system documentation
├── OUTLINE.md                       binding outline of the manual (not built)
├── public/images/manual/            screenshots, one folder per part
├── public/videos/                   videos
├── tests/                           one Playwright spec per chapter that produces its captures
├── playwright/                      capture helpers, auth setup, capture container
├── scripts/                         local app instance, capture runner, publishing, linting
├── .vitepress/                      site configuration and theme
└── .github/workflows/               checks, previews, releases
```

## Writing the manual

- Which chapters and sections exist is decided in `OUTLINE.md`. A new section
  goes into the outline in the same commit.
- Chapter files start with `# <number>. <title>`, and the number matches the
  file name prefix (`10-rohrverwaltung.md` → `# 10. Rohrverwaltung`). The
  sidebar is generated from file names and headings; there is nothing to
  register in `.vitepress/config.ts`.
- Chapter files have no frontmatter.
- Style, terminology, markup and image conventions are described in
  [CLAUDE.md](CLAUDE.md).

Before committing, run the checks CI runs:

```bash
pnpm lint:spelling    # cspell (en, en-GB, de); new terms go into .cspell.json
pnpm lint:gender      # every Gendersternchen written as \*
pnpm lint:captures    # specs and embedded images/videos are consistent
```

## Screenshots and videos

Every image and video in the manual is produced by a Playwright spec in
`tests/` against a local Qonnectra instance with the demo project
"Testprojekt". Nothing in `public/images/` or `public/videos/` is edited by
hand. CI compares the published images with a fresh capture.

Requirements: Docker. The specs run in a container
(`playwright/capture.Dockerfile`) so that fonts and rendering match CI.

```bash
scripts/install-local-ca.sh               # once per machine
scripts/setup-local-qonnectra.sh --reset  # build and start the app, import the demo data
pnpm test:e2e                             # run the specs that are stale against tests/captures.lock
pnpm test:e2e --all                       # run every spec
pnpm test:e2e tests/05-karte.spec.ts      # run named specs
pnpm screenshots:publish                  # copy the captures to public/ and update the lock
scripts/stop-local-qonnectra.sh           # stop the app again
```

Commit `tests/captures.lock` and `tests/videos.lock` together with the images
and videos. The app version is pinned in `scripts/setup-local-qonnectra.sh`
(`QONNECTRA_REF`); raising it is a task of its own, described in
`.claude/skills/qonnectra-update/SKILL.md`.

The demo data, the rules for personal data in images and the known sources of
non-deterministic captures are described in [CLAUDE.md](CLAUDE.md) and
[scripts/qonnectra-demo-data/README.md](scripts/qonnectra-demo-data/README.md).

## Previews and releases

- Every pull request is built as a preview at
  `https://geodock-gmbh.github.io/Qonnectra-docs/pr-<number>/`, every push to
  `main` at `.../branch-main/`. These builds only work under that URL.
- A build for a webserver of its own comes from a release: push a tag `v*` on
  a commit that `test.yml` ran green on. The release workflow builds the site
  for the root path `/` and attaches `qonnectra-docs-<tag>.tar.gz`, `.zip` and
  `SHA256SUMS.txt` to the release. Nothing is deployed automatically.

Details are in [.github/workflows/README.md](.github/workflows/README.md).

## License

AGPL-3.0, see the [LICENSE](https://github.com/Geodock-GmbH/Qonnectra/blob/main/LICENSE)
of the main repository.
