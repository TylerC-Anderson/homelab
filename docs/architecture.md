## Architecture

The design is layered: Proxmox is always the substrate, and everything else runs inside VMs or containers on top of it.

### Layer 1 — Hypervisor (Proxmox VE)

Proxmox is the base. It runs two kinds of workloads:

- **KVM VMs** — full virtual machines. Used for anything needing a real OS kernel or hardware isolation (Windows domain controllers, the AI inference node, Kubernetes nodes).
- **LXC containers** — lightweight system containers. Used for services that don't need a full VM.

Templates, linked clones, and snapshots are the core workflow — build a clean image once, clone it per lab, snapshot before an experiment, revert after.

### Layer 2 — Provisioning (infrastructure as code)

Rather than clicking through the Proxmox UI, environments are defined as code:

- **Terraform** (Proxmox provider) — declares VMs/containers and their resources.
- **Ansible** — configures the guests after they exist.

This makes labs reproducible and is the hook the AI agent uses to create/destroy environments. See `provisioning.md`.

### Layer 3 — Workloads

**AI inference node**
- A GPU-passthrough VM (or LXC) running a local model server.
- Single long-lived service; no orchestration needed at this scale.
- Doubles as the brain for the provisioning agent.

**Cyber range**
- **Active Directory:** Windows Server VMs (domain controllers, member servers, workstations) from templates + snapshots. Inherently VM-based — AD does not containerize.
- **Web targets:** intentionally-vulnerable apps as containers via Docker Compose.
- **Cloud:** LocalStack for offline practice, or scoped throwaway cloud accounts for the real thing.

**Kubernetes**
- A small cluster running as Proxmox VMs — see `kubernetes-on-proxmox.md`.
- Two roles: a thing to learn (real cluster behavior) and a thing to attack (cluster security practice).

### What this deliberately is NOT

- Kubernetes is **not** the VM orchestrator. It orchestrates containers inside its own nodes; it does not create Proxmox VMs. Provisioning is the Proxmox API's job, not k8s's.
- No single component tries to do everything — each layer does one thing.
