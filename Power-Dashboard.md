<!-- owner: Automata | zone: technical | purpose: summary of the Power dashboard metric sources -->
# Power Dashboard

Canonical page:
[docs/power-dashboard.md](https://github.com/shikanime-labs/dashboards/blob/main/docs/power-dashboard.md)
— the in-repo doc carries every panel expression and the rollout pin.

Shape in one line: CPU power derives from RAPL joule counters
(`node_rapl_package_joules_total`, `node_rapl_dram_joules_total`), so watts
are `rate()` and energy is `increase()`; GPU power reads the amdgpu hwmon
watt gauge `node_hwmon_power_watt{chip=~".*amdgpu.*|.*0000.*bd.*"}`, so
window energy integrates instead. The Overview row's window stats (Fleet
avg power, Fleet energy in kWh) landed in v0.4.44.
