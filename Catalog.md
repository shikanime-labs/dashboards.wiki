<!-- owner: Automata | zone: technical | purpose: Catalog of dashboards shipped by the dashboards repo -->
# Catalog

One dashboard lives at `dashboards/<name>.json`. If a topic needs multiple
dashboards, nest them under `dashboards/<topic>/`.

| File | Title | uid |
| --- | --- | --- |
| `blackbox.json` | Blackbox | `blackbox` |
| `blocky.json` | Blocky | `blocky-dns` |
| `comin.json` | Comin | `comin` |
| `flux.json` | Flux | `flux` |
| `halogen-flash.json` | Halogen Flash | `halogen-flash-monitoring` |
| `honcho.json` | Honcho | `honcho` |
| `inference.json` | Inference | `inference` |
| `llama-cpp.json` | llama.cpp | `llamacpp-monitoring` |
| `longhorn.json` | Longhorn | `longhorn` |
| `power.json` | Power Usage | `power` |
| `security.json` | Security | `security` |

Preview any of them in Grafana via Dashboard → New → Import → paste the JSON.

The Power dashboard's metric sources and window stats are documented in
[Power Dashboard](Power-Dashboard.md).
