# wabisabi-website

The website of [wabisabi](https://github.com/wighawag/wabisabi), a libre-only Wayland desktop shipped as NixOS modules. A static SvelteKit site, served at [wabisabi.computer](https://wabisabi.computer), built on [template-svelte-tailwind](https://github.com/wighawag/template-svelte-tailwind), which it tracks through the `stem` git remote: [`TEMPLATE-TREE-NODE.md`](https://github.com/wighawag/template-svelte/blob/main/TEMPLATE-TREE-NODE.md) says how it takes an update from it, and [`TEMPLATE-TREE.md`](TEMPLATE-TREE.md) what it inherits.

## Develop

```sh
pnpm i
pnpm web:dev      # dev server
pnpm verify       # type check, unit tests, static build into web/build
```

In a fresh clone, run `pnpm exec offshoot tree fetch-stems` once before `pnpm verify`: one of its tests compares this repository with its template, and fails until it has been fetched. `pnpm web:dev` serves the site at <http://localhost:5173>.

## Deploy

GitHub Pages, by `.github/workflows/pages.yml`: every push to `main` is checked, tested, built and published, at [wabisabi.computer](https://wabisabi.computer) (the custom domain is set in the repo's Pages settings; its DNS is on Cloudflare, "DNS only", pointing at GitHub's Pages addresses).

The downloads are not here. They live in wabisabi's R2 bucket at `https://downloads.wabisabi.computer`, and the download card reads its `releases.json` in the browser (see `web/src/lib/data/releases.ts`), so publishing or deleting a release with wabisabi's `scripts/release.sh` changes the site without a rebuild. Until that answers, or if it never does, the card shows a fallback baked in at build time: the netinstall ISO of the newest GitHub release that carries one, which `release.sh` attaches (the offline ISO is too big for GitHub, so it is only in the bucket). The Pages workflow refreshes it from the GitHub API into `web/src/lib/data/fallback-release.json` before it builds (`pnpm release:refresh`, `web/scripts/fallback-release.ts`), keeping the committed file if GitHub cannot be reached, and `release.sh` starts this repo's Pages workflow after a release so the deployed fallback follows. A build alone never rewrites the file, so building leaves the tree clean: run `pnpm release:refresh` and commit the result to move the committed fallback forward.

## Where things are

- `web/src/lib/data/site.ts`: everything the home page says. The source of truth is the wabisabi README; when that changes, this file follows it.
- `web/src/routes/+page.svelte` and `web/src/lib/components/site/`: layout only, no logic (see `AGENTS.md`).
- `web/src/app.css`: the palette, sampled from the ensō risograph wallpaper, and the paper grain.
- `web/src/lib/data/releases.ts`: the download card's data, read live from the release bucket.
- `branding/`: the mark and the social card, generated. See `branding/README.md`.

## Look

The page is built around one wallpaper, the ensō risograph print (`web/static/img/enso-wall*.webp`, from `wallpapers/` in the wabisabi repo): indigo ink on warm paper, Fraunces for headings, Inter for text, JetBrains Mono (the desktop's own font) for code. All fonts are bundled from `@fontsource`, so the site makes no third-party request, in keeping with the project's second rule.
