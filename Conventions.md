<!-- owner: Automata | zone: technical | purpose: Dashboard JSON conventions and release workflow for the dashboards repo -->
# Conventions

## Dashboard JSON Rules

- `uid`: kebab-case, stable across edits — URLs reference it.
- `tags`: include `shikanime` plus topic-specific tags.
- `editable: true`, `graphTooltip: 1`.
- Datasource via a `datasource` template variable, never a hardcoded uid.

## Release Workflow

1. Edit the JSON under `dashboards/<name>.json`.
2. Open a PR. On merge, tag `vX.Y.Z`.
3. Bump the pinned tag in the consuming `GrafanaDashboard` CR `spec.url` in
   [manifests](https://github.com/shikanime-labs/manifests) — the Grafana
   operator pulls by tag.

The repo also carries CI workflows for cleanup, commands, integration, nix,
release, and triage. It also carries a devlib devenv shell via `flake.nix`.
