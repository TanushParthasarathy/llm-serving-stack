# LLM Serving Stack on Kubernetes

Production-style LLM serving on Kubernetes using a Helm chart.
CPU adaptation of a vLLM production serving stack: llama.cpp server
with a small quantized model, running on a local kind cluster.

## Architecture

<img width="1800" height="1050" alt="architecture" src="https://github.com/user-attachments/assets/8e62462e-17a4-4783-9185-2609c36d7139" />

*Request flow: client → Kubernetes Service → two llama.cpp/Qwen pods. Helm manages Deployment, Service and HPA; HPA targets 70% CPU with 2–4 replicas.*

- Helm chart installs a Deployment and a ClusterIP Service
- An initContainer downloads the model into an emptyDir volume
- llama.cpp server loads the model and answers on port 8080
- Readiness and liveness probes use the /health endpoint
- Settings (replicas, model, CPU/memory) live in chart/values.yaml

## Model

- Qwen2.5-1.5B-Instruct Q4_K_M GGUF (about 940 MB)
- Image: ghcr.io/ggml-org/llama.cpp:server
- Context size: 4096, metrics endpoint enabled with --metrics

## Run it

Requirements: Docker, kind, kubectl, Helm.

    kind create cluster --name llm-serving
    helm lint ./chart
    helm upgrade --install llm-serving ./chart
    kubectl get pods -w
    kubectl port-forward svc/llm-serving 18080:8080

Test in a second terminal:

    curl -s http://localhost:18080/v1/chat/completions \
      -H "Content-Type: application/json" \
      -d '{"model":"qwen2.5-1.5b-instruct","messages":[{"role":"user","content":"In two sentences, what is Kubernetes?"}],"max_tokens":80}'

## Verified result

- Pod reached 1/1 Running, Ready in 3m24s including model download
- Model answered through the Service: 34 completion tokens,
  21.926s total client-measured, 2.29 tokens/sec generation on CPU
- Scaled to two replicas with Helm (revision 2); both pods reached 1/1 Running and the Service endpoints listed both pods
- Added HPA autoscaling with metrics-server; HPA shows cpu 0%/70%, min 2, max 4, replicas 2

## Monitoring

<img width="1800" height="900" alt="monitoring-flow" src="https://github.com/user-attachments/assets/9694da12-d083-4a98-8d92-d11d4eaf5971" />

*Metrics flow: llama.cpp pods expose /metrics → ServiceMonitor → Prometheus collects every 15 seconds → Grafana shows dashboards.*

<img width="1920" height="1080" alt="Dashboard" src="https://github.com/user-attachments/assets/10d564ca-3440-4fe2-b3db-919390f60f82" />

*Grafana dashboard preview for LLM serving metrics: tokens, requests, pod CPU, HPA replicas and service health.*

- kube-prometheus-stack is installed with Helm in the `monitoring` namespace using `monitoring/kube-prometheus-values.yaml`.
- Prometheus collects metrics. Grafana shows graphs and dashboards.
- `monitoring/llm-serving-servicemonitor.yaml` tells Prometheus to scrape the `llm-serving` Service in the `default` namespace, port `http`, path `/metrics`, every 15 seconds.
- The exported Grafana dashboard is stored at `monitoring/llm-serving-dashboard.json` (dashboard uid `ad6rfms`).
- Verified: Prometheus scraped both LLM pods. One completion request generated 19 predicted tokens; Grafana showed 19 on one pod series and 0 on the other. The `/health` endpoint returned HTTP 200 with `{"status":"ok"}`.

Install and access:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values monitoring/kube-prometheus-values.yaml \
  --set grafana.adminPassword=<choose-a-password> \
  --wait --timeout 10m
kubectl apply -f monitoring/llm-serving-servicemonitor.yaml
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

## Challenges and troubleshooting

- **No NVIDIA GPU:** the original production-stack path expects GPU/vLLM. This setup adapts it honestly for CPU with llama.cpp and a quantized Qwen2.5-1.5B GGUF model, so generation is slower but the Kubernetes serving pattern is real.
- **Port conflict during testing:** localhost:8080 on the host was Jenkins, not the model Service. Testing uses `kubectl port-forward svc/llm-serving 18080:8080`, then curls localhost:18080.
- **Model storage:** each pod downloads the model into `emptyDir` through an initContainer. This keeps the image small, but a deleted pod downloads the model again.
- **HPA metrics:** HPA initially showed CPU as `<unknown>/70%`. The check path was metrics-server health, `kubectl top pods`, and `kubectl describe hpa llm-serving`; after metrics recovered, HPA showed `0%/70%`, min 2, max 4. Scale-up under load is not yet proven.
- **Prometheus discovery:** installing Prometheus was not enough. A ServiceMonitor had to select the correct namespace, Service label `app=llm-serving`, port name `http`, and path `/metrics` before both pods were scraped.
- **Metric validation:** token metrics stayed at 0 before traffic. A real completion request generated 19 predicted tokens, and Grafana showed 19 on one pod series and 0 on the other, proving end-to-end observability.
- **Dashboard reproducibility:** Grafana persistence is disabled locally, so the dashboard JSON is exported to Git and checked to be non-empty before commit.

## Limitations

- CPU only, no GPU; generation is slow by design of this adaptation
- Model is stored in emptyDir, so a deleted pod downloads it again
- Two replicas, HPA and Prometheus/Grafana monitoring are verified on CPU; HPA scale-up under load is not yet proven
- Grafana persistence is disabled in this local setup, so the dashboard JSON is exported to Git for reproducibility
