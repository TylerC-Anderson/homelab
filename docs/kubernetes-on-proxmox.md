## Kubernetes on Proxmox

Kubernetes runs *inside* VMs on Proxmox — Proxmox stays the hypervisor underneath. The mental model:

> **One Proxmox VM = one Kubernetes node.**

A cluster is made of nodes, so a cluster is made of VMs.

### Single-node cluster (start here)

One Proxmox VM running k3s (or minikube/Talos) with the control-plane and worker roles collapsed onto that one node.

- Simplest thing to stand up; near-zero friction.
- Enough to learn the component model and deploy real workloads.
- Could host the AI model as a deployment exercise.

### Multi-node cluster (graduate to this)

Several Proxmox VMs — e.g. one control-plane node plus two workers — joined into one cluster.

- Shows real cross-node scheduling and high availability.
- More realistic security surface to practice against (RBAC, service-account tokens, lateral movement between nodes).
- Still created through the provisioning layer — each node VM is a Terraform resource, so standing up the cluster is itself an infrastructure-as-code exercise.

### Distribution options

- **k3s** — lightweight, single-binary, fast to install. Good default for a homelab.
- **Talos** — minimal immutable OS, API-managed, no SSH. More "production-shaped," steeper but instructive.
- **minikube** — quickest local single-node cluster for throwaway testing.

### Two reasons k8s is here

1. **Learn it** — get hands-on with the real component model, not just diagrams.
2. **Attack it** — a disposable cluster to practice Kubernetes security (RBAC escalation, token abuse, misconfig hunting) as part of the broader red-team studies.

Note: this cluster does **not** provision the rest of the homelab. It's a workload and a target, not the control plane.
