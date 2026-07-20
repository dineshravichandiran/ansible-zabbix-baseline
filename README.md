# Ansible: Zabbix Onboarding + Host Baseline

Ansible automation that takes a fresh Linux host from "just provisioned" to "monitored and hardened": time sync, a scoped firewall, unattended security patching, log rotation, and Zabbix agent registration — all idempotent, all from inventory variables instead of hand-configured per host.

This is the piece that was missing next to the rest of this account's monitoring/IaC/CI-CD work: everything else here provisions or observes infrastructure, this is what actually configures the host once it exists.

## Why this shape

Manually onboarding a host into monitoring is a checklist: install the agent, point it at the right server, set the hostname, open exactly one firewall port, don't forget time sync (Zabbix trigger timing depends on it), don't forget log rotation (this exact repeatable-baseline theme is `linux-log-rotation`'s config, reused here as a template so both projects manage the same convention). Every one of those is easy to skip under pressure and easy to get subtly wrong by hand across a fleet. This playbook is that checklist, made idempotent and re-runnable.

## What it does

| Role | Task |
|---|---|
| `baseline` | chrony (time sync), UFW (default-deny, SSH + Zabbix agent port only), unattended-upgrades, logrotate policy |
| `zabbix_agent` | Registers the official Zabbix apt repo, installs `zabbix-agent2`, templates its config from inventory vars (`Server`, `Hostname`, `ListenPort`), ensures the service is enabled and running |

```
ansible-zabbix-baseline/
├── site.yml                    # main playbook
├── inventory/hosts.ini         # real-fleet inventory (placeholder hosts)
├── group_vars/all.yml          # zabbix_server_ip and role toggles
├── roles/
│   ├── baseline/
│   └── zabbix_agent/
└── test/                       # Docker-based test environment (see below)
```

## Run it yourself

Target real hosts by filling in `inventory/hosts.ini` and `group_vars/all.yml` (at minimum, `zabbix_server_ip`), then:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --check          # dry run first
ansible-playbook site.yml
```

## How this was actually tested

Real hosts weren't available, so this was verified against two systemd-capable Ubuntu containers ([`geerlingguy/docker-ubuntu2204-ansible`](https://hub.docker.com/r/geerlingguy/docker-ubuntu2204-ansible), the image the Ansible community itself uses for role testing) via Ansible's `docker` connection plugin — real package installs, a real templated config, a real systemd service, not a syntax check:

```bash
cd test && docker compose up -d
cd ..
ansible-playbook -i test/inventory.ini site.yml
ansible-playbook -i test/inventory.ini site.yml   # run again — should report 0 changed
```

The second run reporting zero changes is the actual proof of idempotency, not an assumption — re-running a playbook against an already-configured host should touch nothing.

**One documented limitation:** UFW needs netfilter access this container test environment doesn't grant without more privilege than is reasonable to hand a test container, so the firewall role is skipped when it detects a Docker environment (`ansible_virtualization_type != "docker"`) and runs for real on actual hosts/VMs. Every other task — chrony, unattended-upgrades, logrotate, and the full Zabbix agent install/config/service lifecycle — runs and is verified for real in the container test.

## License

See [LICENSE](LICENSE).
