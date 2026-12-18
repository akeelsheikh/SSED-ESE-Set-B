# Online Food Ordering on Kubernetes

Student: **Akeel Ahmad** · Roll number: **202401100400020**

This repository packages the supplied Angular and Spring Boot demo application and provides Kubernetes, Prometheus, and Grafana configuration. Docker Hub image names are `akeelahmad8639/food-ordering-frontend:1.0.0` and `akeelahmad8639/food-ordering-backend:1.0.0`.

## Build and publish images

Run from the repository root. Log in to Docker Hub first (`docker login`).

```sh
docker build -f frontend/Dockerfile -t akeelahmad8639/food-ordering-frontend:1.0.0 .
docker build -f backend/Dockerfile -t akeelahmad8639/food-ordering-backend:1.0.0 .
docker push akeelahmad8639/food-ordering-frontend:1.0.0
docker push akeelahmad8639/food-ordering-backend:1.0.0
```

## Deploy application

Requires a Kubernetes cluster and a default StorageClass for dynamic PVC binding. The MySQL Secret contains demo values; change them before using a shared cluster. Do not commit real credentials.

```sh
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml -f k8s/02-secret.yaml -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml -f k8s/06-frontend.yaml
kubectl -n food-ordering rollout status deployment/mysql
kubectl -n food-ordering rollout status deployment/backend
kubectl -n food-ordering rollout status deployment/frontend
kubectl get pods,svc,pvc -n food-ordering
```

Application URL options:
- Minikube: `minikube service frontend -n food-ordering --url` (NodePort 30080).
- Any cluster: `kubectl -n food-ordering port-forward svc/frontend 8081:80`, then http://localhost:8081.
- Optional Ingress: enable an Ingress controller, apply `k8s/07-ingress.yaml`, and map `food-ordering.local` to the ingress address.

The Angular app uses same-origin `/api`; NGINX proxies it to the backend Service. To verify:

```sh
kubectl -n food-ordering port-forward svc/backend 8080:8080
curl http://localhost:8080/api/menu
curl -X POST http://localhost:8080/api/orders -H 'Content-Type: application/json' -d '{"items":[{"id":1,"name":"Margherita Pizza","price":249}]}'
curl http://localhost:8080/health
curl http://localhost:8080/actuator/prometheus
```

Orders are demo responses held in memory; the MySQL deployment, PVC, and environment-based JDBC configuration are provided as the requested database baseline. Menu/orders are not persisted by the supplied starter API.

## Monitoring

Apply after the app is healthy:

```sh
kubectl apply -f monitoring/prometheus-grafana.yaml
kubectl -n food-ordering rollout status deployment/prometheus
kubectl -n food-ordering rollout status deployment/grafana
kubectl -n food-ordering port-forward svc/prometheus 9090:9090
kubectl -n food-ordering port-forward svc/grafana 3000:3000
```

Prometheus: http://localhost:9090/targets — expected job `food-ordering-backend` UP.
Grafana: http://localhost:3000 (demo user/password: `admin` / `admin`; change for any shared environment). The Prometheus data source and latency alert are provisioned automatically. Import `grafana/food-ordering-dashboard.json` using Dashboards > New > Import.

PromQL:

1. Request rate (requests per second): `sum(rate(http_server_requests_seconds_count[5m]))`
2. p95 latency (seconds): `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
3. HTTP 5xx rate: `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))`

Issue requests repeatedly to populate the five-minute rate windows. Enable Spring's histogram buckets via application.properties. Alert rule `Food Ordering High API Latency` is provisioned from `grafana/provisioning/alerting/food-ordering-alert.yaml`; the same rule is mounted by the monitoring manifest. It evaluates every 30s, remains pending for 2m, and uses a p95 > 1 second query guarded by traffic > 0.1 requests/s. No data is treated as OK to avoid idle traffic alerts. Verify its state in Alerting > Alert rules. The dashboard includes backend scrape availability; kube-state-metrics is not deployed.

## Verification and evidence

Capture screenshots after deployment of `kubectl get pods,svc,pvc -n food-ordering`, Prometheus Targets, the three query results, Grafana dashboard panels, and the alert rule state. Screenshots and live cluster output must be collected from the student's cluster; none are fabricated in this repository. If PVC remains Pending, check `kubectl get storageclass` and cluster provisioning.

## Cleanup

```sh
kubectl delete namespace food-ordering
```
