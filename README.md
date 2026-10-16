# containerd & CRI Runtime Studio (tp-containerd)

[![SLSA Level 3](https://img.shields.io/badge/SLSA-Level%203-success?style=flat-square&logo=sigstore)](https://slsa.dev)
[![DevSecOps 9+](https://img.shields.io/badge/DevSecOps-9%2B%20Pillars-blue?style=flat-square&logo=kubernetes)](https://talaripradeep.info)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Production Repository:** [`Pradeeptalari14/tp-containerd`](https://github.com/Pradeeptalari14/tp-containerd)  
> **Interactive Studio Workspace:** [https://talaripradeep.info/tools/containerd/](https://talaripradeep.info/tools/containerd/)  
> **Visual Flow Canvas:** [https://talaripradeep.info/studios/flow/?studio=containerd](https://talaripradeep.info/studios/flow/?studio=containerd)  
> **Architecture Center:** [https://talaripradeep.info/architecture/](https://talaripradeep.info/architecture/)

---

## 🏛️ Overview
Low-level container runtime engine with systemd cgroups v2, gVisor sandboxing, and eStargz lazy image pulling.

This repository is built following the **9+ DevSecOps / SRE Governance Principles**:
1. **Cosign SLSA L3**: Keyless container and manifest attestation recorded to Rekor.
2. **Semgrep AST Guardrails**: Pre-commit AST rules preventing taint paths and plaintext credentials.
3. **CycloneDX SBOM**: Syft-generated Software Bill of Materials with Grype zero High/Critical CVE gating.
4. **Kyverno Admission Policies**: Enforcing CIS Kubernetes hardening, non-root users, and read-only filesystems.
5. **eBPF In-Kernel Runtime Observability**: Tetragon tracing and live syscall profiling.
6. **GitOps Zero-Drift Synchronization**: ArgoCD/Flux continuous declarative reconciliation.
7. **MELT Golden Signals**: OpenTelemetry traces, Prometheus metrics, and structured logging.
8. **Automated SRE Remediation**: Self-healing circuits and SLO compliance.
9. **Zero-Trust Microsegmentation**: Strict SPIFFE/mTLS and encrypted storage volumes.

---

## 📄 Primary Configuration: `config.toml`

```yaml
version = 2

[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.9"
  enable_unprivileged_ports = false

  [plugins."io.containerd.grpc.v1.cri".containerd]
    default_runtime_name = "runc"
    snapshotter = "stargz"

    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        SystemdCgroup = true

    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc]
      runtime_type = "io.containerd.runsc.v1"
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runsc.options]
        TypeUrl = "io.containerd.runsc.v1.options"
        ConfigPath = "/etc/containerd/runsc.conf"

```

---

## 🚀 Quickstart & Verification

```bash
# 1. Clone repository
git clone https://github.com/Pradeeptalari14/tp-containerd.git
cd tp-containerd

# 2. Run verification drill
bash scripts/validate.sh
```

---

## 📜 License
MIT License. Copyright (c) 2026 Talari Pradeep. All rights reserved.
