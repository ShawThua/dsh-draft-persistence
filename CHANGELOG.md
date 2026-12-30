# Changelog

## 0.1.5 — 2026-12-30

Documentation only; `index.js` and `client.js` are unchanged.

- README (English and Chinese): a new "single-Host web setup" section near the
  top lists all three plugins of the suite (dsh-web-updater,
  dsh-draft-persistence, dsh-reconnect-guard) and links the suite overview in
  dsh-web-updater's docs.

## 0.1.4 — 2026-12-13

Documentation only; `index.js` and `client.js` are unchanged.

- README (English and Chinese): a new section, *The setup this comes from*, states
  the case the plugin exists for before the feature list — one Host serving a PC
  and a phone, where `localStorage` is scoped to a single window of a single
  origin and therefore cannot hold a draft that has to follow the user.

## 0.1.3 — 2026-11-19

Packaging and documentation only; `index.js` and `client.js` are unchanged.

`0.1.2` was published once during the 2026-11-15 test cycle and then unpublished, so npm
refuses that version number forever (E400); this release takes `0.1.3` instead.

- `package.json`: `keywords` gained `deepseek` and `web-ui`; `assets` is now shipped in `files`.
- New 512×512 raster icon at `assets/icon.png`, used as the plugin-market tile.
  `icon.svg` stays the bundle icon; the catalog only accepts raster images.
- README (English and Chinese): the install section now opens with the single
  `dsh plugin --profile web add …` command, and the plugin-manager route moved
  into a collapsed block.

## 0.1.1 — 2026-11-15

Documentation only.

- README: npm version badge and the npm package name as an install source.
- No runtime changes; `index.js` and `client.js` are identical to 0.1.0.

## 0.1.0 — 2026-11-14

First public release.

- Host half: serialized `DraftStore` with atomic commits to `$DSH_HOME/storages/dsh-draft/drafts.json`,
  exposed through a loopback-only `/dsh-draft/{health,get,put,delete,list}` route registered on the public
  `webServer` service.
- Client half: a `conversation.input.dock` component that mirrors the viewed Session's composer draft
  (700 ms debounce, 3 s maximum wait) and restores it with `setDraft(snapshot)`, including reference and
  command chips.
- Clearing the composer deletes the record immediately; failed sends keep it.
- Optimistic revisions with conflict detection; a newer Host copy wins on mount when nothing was typed yet.
- Plaintext storage, loopback-only access, 400-Session / 300k-character caps.
- 22 unit tests plus a headless-Chrome end-to-end script; verified on DSH 0.2.2-rc.1 and re-verified on 0.2.2-rc.3 (2026-11-14).







