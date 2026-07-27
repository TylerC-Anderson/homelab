## Homelab

A personal homelab built around two goals:

1. **Local AI inference** — self-hosted models for experimentation, and an agent that can spin up and tear down lab environments on demand.
2. **A self-study cyber range** — disposable environments for cloud, web, and Active Directory red-team practice.

Both run on a single Proxmox VE server at home.

### Why

- Own the full stack end to end, from hypervisor to workload.
- Snapshot-and-revert labs so practice environments are cheap to break and reset.
- A hands-on place to practice infrastructure-as-code, GPU-served inference, and Kubernetes.

### Base architecture

- **Hypervisor:** Proxmox VE — KVM virtual machines + LXC containers.
- **Provisioning layer:** the Proxmox API driven by Terraform + Ansible, so environments are reproducible and an agent can stand them up or tear them down.
- **AI inference:** a GPU-passthrough VM (or LXC) running a local model server (e.g. Ollama or vLLM).
- **Lab ranges:** VM templates + snapshots for Active Directory; containers via Docker Compose for web targets; LocalStack or scoped cloud accounts for cloud practice.
- **Kubernetes:** a small k3s/Talos cluster running as Proxmox VMs — both something to learn and something to attack.

### Repo layout

- `docs/architecture.md` — the layered design and how the pieces fit.
- `docs/provisioning.md` — the Proxmox API / Terraform / Ansible provisioning path, and the agent angle.
- `docs/kubernetes-on-proxmox.md` — running k8s as VMs on Proxmox; single-node vs multi-node.

### Status

Planning stage — capturing the idea before building.
