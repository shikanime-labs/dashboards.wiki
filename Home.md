<!-- owner: Automata | zone: technical | purpose: Index of the dashboards wiki -->
# Dashboards

Grafana dashboards for the Shikanime fleet. The Grafana operator pulls each
dashboard from this repo by tag. App manifests carry only the
`GrafanaDashboard` CR pointing here.

- Upstream: <https://github.com/shikanime-labs/dashboards>
- Language: JSON, the Grafana dashboard model
- License: Apache-2.0

## Pages

- [Catalog](Catalog.md) — every dashboard in `dashboards/` with its uid and topic.
- [Conventions](Conventions.md) — dashboard JSON rules and the release/rollout workflow.
- [Power-Dashboard](Power-Dashboard.md) — metric sources behind the Power Usage dashboard.
