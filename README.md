# LLM Serving Stack on Kubernetes

Production-style LLM serving on Kubernetes using a Helm chart.
CPU adaptation of a vLLM production serving stack: llama.cpp server
with a small quantized model, running on a local kind cluster.

## Architecture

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

## Limitations

- CPU only, no GPU; generation is slow by design of this adaptation
- Model is stored in emptyDir, so a deleted pod downloads it again
- Two replicas and HPA verified on CPU; Prometheus/Grafana observability is the next step
- Prometheus/Grafana observability is planned, not yet installed
