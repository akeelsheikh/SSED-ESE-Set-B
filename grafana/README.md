# Grafana import
1. Start the monitoring stack in the root README.
2. Forward Grafana: `kubectl -n food-ordering port-forward svc/grafana 3000:3000`.
3. Open http://localhost:3000 and sign in with the demo credentials documented in the root README.
4. Import `food-ordering-dashboard.json`; select the provisioned Prometheus data source if prompted.

Latency alert condition: use the 95th percentile expression
`histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
with threshold > 1, pending period 2m, evaluation interval 30s. Add a second expression/condition requiring
`sum(rate(http_server_requests_seconds_count[5m])) > 0.1` to avoid firing with no traffic. Grafana-managed alert rules are version-specific; configure from Alerting > Alert rules and verify state in the UI.
