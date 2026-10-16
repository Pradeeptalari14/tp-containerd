# containerd & CRI Runtime High-Performance Platform (`tp-containerd`)

[![SLSA Level 3](https://img.shields.io/badge/SLSA-Level%203-success?style=flat-square&logo=sigstore)](https://slsa.dev)
[![DevSecOps 9+](https://img.shields.io/badge/DevSecOps-9%2B%20Pillars-blue?style=flat-square&logo=kubernetes)](https://talaripradeep.info)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-Passing-brightgreen?style=flat-square&logo=githubactions)](https://github.com/Pradeeptalari14/tp-containerd/actions)

> **Production Repository:** [`Pradeeptalari14/tp-containerd`](https://github.com/Pradeeptalari14/tp-containerd)  
> **Interactive Studio Workspace:** [https://talaripradeep.info/tools/containerd/](https://talaripradeep.info/tools/containerd/)  
> **Visual Flow Canvas:** [https://talaripradeep.info/studios/flow/?studio=containerd](https://talaripradeep.info/studios/flow/?studio=containerd)  
> **Architecture Center:** [https://talaripradeep.info/architecture/](https://talaripradeep.info/architecture/)

---

## 🏛️ Production Architecture Flow

```mermaid
flowchart TD
    subgraph K8sNode ["Kubernetes Worker Node"]
        Kubelet["kubelet Daemon"] -->|CRI gRPC API| Socket["/run/containerd/containerd.sock"]
    end

    subgraph ContainerdEngine ["containerd Core Runtime"]
        Socket --> CRIPlugin["io.containerd.grpc.v1.cri"]
        CRIPlugin --> Snapshotter["eStargz Snapshotter (Lazy Pulling)"]
        Snapshotter --> Registry["OCI Image Registry (GHCR)"]
    end

    subgraph RuntimeHandlers ["OCI Execution Handlers"]
        CRIPlugin -->|Standard Workloads| Runc["runc v2 (systemd cgroup v2)"]
        CRIPlugin -->|Untrusted Workloads| Runsc["gVisor runsc (Sandbox microVM)"]
    end

    subgraph LinuxKernel ["Host OS & Kernel Hardening"]
        Runc --> LinuxKernelNS["Namespaces, cgroups v2, seccomp"]
        Runsc --> UserSpaceKernel["gVisor Sentry (Intercepts Syscalls)"]
        Tetragon["Cilium Tetragon eBPF"] -->|Syscall Audit| KernelSecurity["Kernel Security Telemetry"]
    end
```

---

## 🛡️ Core Engineering & 9+ DevSecOps / SRE Governance Principles

This platform implements the **9+ enterprise DevSecOps and SRE governance principles**, ensuring audited supply-chain security, zero-drift declarative state, and automated resilience:

| Governance Pillar | Implementation in containerd Platform | Production Guarantee |
|---|---|---|
| **1. Cosign SLSA L3** | Verify container image digests and signatures via CRI before extraction | Prevents execution of unverified, poisoned supply-chain images |
| **2. Semgrep AST** | Validate `config.toml` structure for secure runtime handler declarations | Prohibits default root privileges and privileged capability leaks |
| **3. CycloneDX SBOM** | Continuous vulnerability analysis of containerd and runc binaries | Guarantees compliance against container escape CVEs (e.g. CVE-2024-21626) |
| **4. Kyverno Admission** | Enforce `RuntimeClass: gvisor` on all multi-tenant and untrusted pods | Isolates hostile tenant code from host kernel syscalls |
| **5. eBPF Tetragon** | Monitor `execve`, `openat`, and socket syscalls directly in the Linux kernel | Real-time mitigation and kill-signals on privilege escalation attempts |
| **6. GitOps Zero-Drift** | Node-level daemon configuration synced via Ansible/Talos/Kustomize | Prevents configuration drift on worker node container runtimes |
| **7. MELT Signals** | Expose containerd metrics (active containers, snapshotter latency, memory PSI) | Immediate node-pressure alerts before nodes enter DiskPressure |
| **8. Automated SRE Repair** | Automated worker node cordoning and eviction upon CRI socket failure | Protects cluster scheduling reliability and pod availability |
| **9. Zero-Trust Isolation** | Full user-space kernel virtualization via gVisor `runsc` | Host kernel is protected even if a container is fully compromised |

---

## 💻 Infrastructure & Software Technology Stack

| Architectural Layer | Technology & Tools | Production Role |
|---|---|---|
| **Container Engine** | containerd v2.0+ (CNCF Graduated Runtime) | Industrial-strength, lightweight container execution and lifecycle daemon |
| **Default OCI Runtime** | runc v1.1+ with systemd cgroup v2 | Standard, high-performance container execution with kernel namespaces |
| **Sandbox OCI Runtime** | gVisor (`runsc`) user-space kernel | Multi-tenant isolation intercepting and handling application syscalls |
| **Image Snapshotter** | eStargz (stargz-snapshotter) | Lazy image pulling enabling pod startup before full layers are downloaded |
| **CLI & Debugging** | `crictl`, `ctr` debugging utilities | Production Kubernetes CRI troubleshooting and container inspection |
| **Security & Auditing** | AppArmor, seccomp, Cilium Tetragon eBPF | Deep kernel hardening and real-time execution threat interception |

---

## 🎯 Where to Use (Real-World Production Scenarios)

### 1. Multi-Tenant Untrusted Code Execution
Run arbitrary customer code, AI agent scripts, or user sandboxes safely using the gVisor `runsc` runtime handler, completely insulating the host Linux kernel.

### 2. High-Throughput Pod Autoscaling with Lazy Pulling
Drastically reduce cold-start latency for large AI/ML container images (5GB+) by using the eStargz snapshotter to start execution within seconds of scheduling.

### 3. Hardened Enterprise Kubernetes Node Infrastructure
Eliminate legacy Docker daemon bloat across worker nodes, enforcing strict systemd cgroup v2 boundaries and non-root execution guidelines.

---

## 📋 Step-by-Step SRE Deployment & Verification Runbook

### Phase 1: containerd Configuration & Handler Setup
```bash
# 1. Inspect containerd CRI socket and active runtimes
crictl info | jq .config.containerd.runtimes

# 2. Deploy hardened configuration
sudo cp config.toml /etc/containerd/config.toml
sudo systemctl restart containerd

# 3. Verify containerd service status
sudo systemctl status containerd --no-pager
```

### Phase 2: RuntimeClass Verification & Container Execution
```bash
# Create RuntimeClass for gVisor in Kubernetes
kubectl apply -f - <<EOF
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
EOF

# Test sandboxed pod deployment
kubectl run gvisor-test --image=alpine --runtime-class=gvisor --restart=Never -- dmesg
kubectl logs gvisor-test | grep -i "gVisor"
```

### Phase 3: SRE Triage & Failure Remediation Matrix
| Incident Symptom | Underlying Root Cause | Rapid SRE Remediation Command |
|---|---|---|
| **CRI Socket Unresponsive** | containerd deadlocked or out of file descriptors | `sudo systemctl restart containerd && crictl info` |
| **DiskPressure on Worker Node** | containerd image/snapshotter cache filling root partition | `crictl rmi --prune` & inspect `/var/lib/containerd/io.containerd.snapshotter.v1.stargz` |
| **Sandbox Pod CrashLoop** | Unsupported syscall blocked by gVisor Sentry kernel | Run `strace` or check host `/var/log/runsc.log` for blocked syscalls |
| **Image Pull Timed Out** | Private registry token expired or rate-limited | Verify registry credentials in containerd config or inspect CRI pull logs |

---

## 🚀 Quickstart & Verification Drill

```bash
# 1. Clone repository
git clone https://github.com/Pradeeptalari14/tp-containerd.git
cd tp-containerd

# 2. Run automated validation script
chmod +x scripts/validate.sh
./scripts/validate.sh
```

---

## 📄 License & Security Policy

- **License**: [MIT License](LICENSE) — Copyright (c) 2026 Talari Pradeep. All rights reserved.
- **Security Policy**: See [SECURITY.md](SECURITY.md) for vulnerability disclosure and triage workflows.

---
*Synchronized with [Talari Pradeep Developer Studios](https://talaripradeep.info/studios/) & [Repository Learning DAG](https://talaripradeep.info/tools/repo-learning/)*
