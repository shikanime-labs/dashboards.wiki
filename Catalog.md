<!-- owner: Automata | zone: technical | purpose: Catalog of dashboards shipped by the dashboards repo -->
# Catalog

One dashboard per topic at `dashboards/<name>.json`; nest under
`dashboards/<topic>/` only when a topic needs multiple dashboards.

| File | Title | uid |
| --- | --- | --- |
| `blackbox.json` | Blackbox | `blackbox` |
| `blocky.json` | Blocky | `blocky-dns` |
| `halogen-flash.json` | Halogen Flash | `halogen-flash-monitoring` |
| `honcho.json` | Honcho | `honcho` |
| `llama-cpp.json` | llama.cpp | `llamacpp-monitoring` |

Preview any of them in Grafana via Dashboard → New → Import → paste the JSON.
