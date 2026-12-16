# k8s-vllm-inference-platform

LLM inference platform on Kubernetes, serving models with vLLM on Spot GPU nodes.

**Status:** scaffolding only; nothing is deployable yet.

| Directory | Planned contents |
|-----------|------------------|
| `terraform/` | GKE/EKS cluster with CPU and Spot GPU node pools |
| `k8s/` | NVIDIA GPU Operator, DCGM/Prometheus, vLLM and KEDA manifests |
| `gateway/` | Unified `go-llm-gateway` |
| `benchmarks/` | vLLM / GuideLLM sweeps and charts |
| `docs/` | `DESIGN.md` |
