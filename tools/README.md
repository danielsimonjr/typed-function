# tools/

Helper files for build and test tooling. Nothing here is invoked directly by
`package.json` scripts or CI today; the folder is kept because scripts dropped
into it inherit the settings below.

| Path | Purpose |
|------|---------|
| `tools/cjs/package.json` | `{"type": "commonjs"}` — marks `tools/cjs/` as CommonJS so a script placed there parses as CJS even though the repo root is `"type": "module"`. |

No tool in this folder is referenced by `package.json`, `.github/workflows/`,
or other scripts as of 2026-12-28. Add new tools as files (or subfolders with a
`package.json` when they need a module type), and document them in the table
above together with every reference that invokes them.
