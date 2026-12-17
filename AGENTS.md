# AGENTS.md — {{project_name}}

This application follows the **M.F. Miller Supply Co.** engineering and visual design baseline.

- **Engineering Spec:** `https://mfmillersupplyco.com/preferences.txt`
- **Brand & Tokens:** `https://mfmillersupplyco.com/brand.txt` · `https://mfmillersupplyco.com/brand/tokens.json`

## Shared Studio UI (`@mfmiller-supply-co/ui`)

- Prefer shared primitives, hooks, and overlays from `@mfmiller-supply-co/ui` (`./primitives`, `./hooks`, `./overlays`, `./tokens.css`, `./prose.css`) over duplicating `StudioMark`, `Kbd`, `BottomSheet`, `ResponsiveMenu`, `ImageLightbox`, `useScrollHideNav`, or `useSwipeToDismiss`.
- Keep `.npmrc` strictly scope-only (`@mfmiller-supply-co:registry=https://npm.pkg.github.com`); auth tokens belong exclusively in developer `~/.npmrc` (`gh auth refresh -h github.com -s read:packages`) or CI `setup-node`.
- Keep `@source "../node_modules/@mfmiller-supply-co/ui/dist";` in `src/globals.css` so Tailwind v4 scans shared component classes.

## Non-Negotiable Guardrails

1. **Zero trackers & self-hosted fonts:** No third-party analytics scripts, ad pixels, or external font CDNs.
2. **Semantic tokens only:** Never hardcode brand hex colors in JSX; use semantic CSS custom properties and Tailwind theme tokens.
3. **Compositor safety:** Never apply `backdrop-filter` / `backdrop-blur` to static/repeated cards or floating `<canvas>` HUDs; reserve blur for sticky chrome and modal sheets.
4. **Sculpted `<Kbd>` keycaps:** Render every keyboard shortcut using `<Kbd>` from `@mfmiller-supply-co/ui/primitives` with `hideOnMobile` on interactive shortcut hints.
5. **Verification & approval gate:** Run `pnpm verify` (`typecheck` + `build`) before committing. Never `git push`, deploy, mutate remote databases/secrets, or change DNS without explicit human approval.
