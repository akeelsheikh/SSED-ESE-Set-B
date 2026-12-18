# Grafana dashboard and alert
1. Start the monitoring stack in the root README.
2. Forward Grafana: `kubectl -n food-ordering port-forward svc/grafana 3000:3000`.
3. Open http://localhost:3000 and sign in with the demo credentials documented in the root README.
4. Import `food-ordering-dashboard.json`; select the provisioned Prometheus data source if prompted.
5. The alert rule is provisioned from `provisioning/alerting/food-ordering-alert.yaml` and mounted by `monitoring/prometheus-grafana.yaml`.

The rule is named **Food Ordering High API Latency**, evaluates every 30 seconds, and fires after the guarded p95 latency remains above 1 second for 2 minutes. The PromQL also requires traffic above 0.1 requests/second; NoData is treated as OK. The rule can be demonstrated by generating sufficient traffic and temporarily increasing the threshold/query sensitivity in a test environment, then restoring it.
