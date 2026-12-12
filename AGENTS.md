# Agents

This repo is the default `magic teach` marketplace: one TOML doc per CLI/API in `docs/`.

- Run `magic teach guide` first: schema, caps, lint rules, vars, overlays, example. It matches the installed magic.
- Source of truth: the tool's official docs and real `--help`. Never invent flags.
- No secrets, tenants, project ids or other org data here: per-user values are `[[var]]`s (lists: `kind = "list"`); secrets are `secret = true` vars. Team values belong in a private marketplace's `overlays/` (see README).
- Every change: `magic teach lint docs/<tool>.toml` prints nothing, bump `doc_version`, then `magic teach index .` and commit the doc and `teach-index.toml` together. CI fails otherwise.
- One tool per PR.
