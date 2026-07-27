## Provisioning

How environments get created and destroyed — and where the AI agent fits.

### The control plane is the Proxmox API

Proxmox exposes an API that can create VMs and containers, clone templates, take snapshots, and start/stop guests. Everything below is a way of driving that API.

### Terraform + Ansible

- **Terraform** (Proxmox provider) declares the desired set of VMs/containers: which template, how much CPU/RAM/disk, which network. `terraform apply` reconciles reality to that declaration.
- **Ansible** takes over once a guest exists: installs packages, joins domains, drops in config, seeds a vulnerable app.

Split of responsibility: Terraform owns *what exists*, Ansible owns *what's inside it*.

### The agent angle

The goal is to give the local AI inference service the ability to stand up a lab from a plain-language request — e.g. "spin up a small AD domain with one DC and two workstations."

The agent does not talk to Proxmox in some special way — it calls the **same** provisioning layer a human would:

1. Agent maps the request to a Terraform/Ansible definition (or a pre-baked range template).
2. Agent runs `terraform apply` / the Ansible playbook.
3. Proxmox API creates the VMs/containers.
4. Agent reports back the range details.
5. Teardown is the reverse — `terraform destroy` or a snapshot revert.

### Why not have the agent orchestrate with Kubernetes

Kubernetes schedules containers within its own nodes; it cannot create Proxmox VMs (short of KubeVirt, which inverts the whole setup). AD ranges need real VMs. So the provisioning control plane is Proxmox + Terraform/Ansible, not k8s.

### Candidate tools to evaluate

- **Ludus** — Proxmox-native cyber-range automation, purpose-built for red-team labs (including automated AD deploys). Close to this whole idea out of the box; worth trying before building from scratch.
- **GOAD (Game of Active Directory)** — pre-built vulnerable AD lab.
- **Packer** — for baking reusable VM templates that Terraform then clones.
