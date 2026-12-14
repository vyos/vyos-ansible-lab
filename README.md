# vyos-ansible-lab

Hands-on VyOS automation with Ansible and its collections: vyos.vyos,
vyos.blueprints and vyos.rest. Companion repo for the VyOS blog series.

The lab grows with the series. Each post has a Git tag with the exact state it
describes; `main` always holds the latest.

| Post | Tag | What it adds |
|---|---|---|
| 1. From NetBox to a running VyOS gateway with Ansible | `post-1-netbox-gateway` | NetBox inventory, playbooks, NetBox seed |

```
git clone https://github.com/vyos/vyos-ansible-lab.git && cd vyos-ansible-lab
git checkout post-1-netbox-gateway    # optional: the exact state of post 1
```

## What post 1 builds

Two VyOS edge gateways, gw1 and gw2, configured by Ansible from data in NetBox:

- **Base system:** hostname, DNS, NTP, syslog, default route
- **Interfaces:** descriptions, MTU and IP addresses from NetBox
- **Source NAT** for the LAN
- **Zone-based firewall:** WAN, LAN, management and the router itself
- **VRRP:** shared LAN gateway 10.10.0.1, gw1 master

| Network | Subnet | gw1 | gw2 | Other |
|---|---|---|---|---|
| WAN (eth0) | 203.0.113.0/24 | .2 | .3 | upstream router .1 |
| LAN (eth1) | 10.10.0.0/24 | .2 | .3 | VRRP virtual address .1 |
| Management (eth2) | 192.168.122.0/24 | .21 | .22 | NetBox, control node |

## Repository layout

```
ansible.cfg                  NetBox is the inventory; SSH settings
requirements.txt             Python packages for the control node
requirements.yml             Ansible collections
inventories/lab/
  netbox.yml                 NetBox dynamic inventory
  group_vars/platforms_vyos.yml
                             how to reach VyOS + mapping of NetBox data
playbooks/
  00_seed_netbox.yml         creates the lab data in NetBox (run once)
  vars/netbox_seed.yml       the lab data: addresses, policy
  10_base.yml                step 1: system basics
  20_interfaces.yml          step 2: interfaces from NetBox
  30_nat.yml                 step 3: source NAT
  40_firewall.yml            step 4: zone-based firewall
  50_vrrp.yml                step 5: VRRP
  site.yml                   steps 1-5 in order
  99_validate.yml            show commands to check the result
```

## Requirements

| Component | Version |
|---|---|
| VyOS | rolling (tested with a September 2026 build); 1.5 LTS works the same |
| NetBox | 4.x (tested with 4.4 and 4.7) |
| Control node | Linux or macOS, Python 3.11-3.13, Git |
| ansible-core | 2.18 |
| vyos.vyos | 6.2.0 |
| netbox.netbox | 3.24 |

Two VyOS VMs with three interfaces each, on any hypervisor.

## Quick start

### 1. Control node

```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

### 2. Routers: day-0 bootstrap

Create an SSH key for Ansible and print its public part:

```
ssh-keygen -t ed25519 -N '' -C ansible-lab -f ~/.ssh/vyos_lab
cut -d' ' -f2 ~/.ssh/vyos_lab.pub
```

On each router's console (use `192.168.122.22/24` on gw2):

```
configure
set interfaces ethernet eth2 address 192.168.122.21/24
set service ssh
set system login user ansible authentication public-keys ansible-lab type ssh-ed25519
set system login user ansible authentication public-keys ansible-lab key '<paste the key printed above>'
commit
save
exit
```

Ansible does everything else. Host keys are saved to `~/.ssh/known_hosts` on
the first connection, without a prompt.

### 3. NetBox

No NetBox yet? The quickest way is
[netbox-docker](https://github.com/netbox-community/netbox-docker).

Create two API tokens in NetBox (user profile -> API Tokens): one with write
access for seeding, one read-only for the inventory. Adjust the addresses in
`playbooks/vars/netbox_seed.yml` to your lab, then seed NetBox once:

```
export NETBOX_API=http://localhost:8000
read -rs NETBOX_TOKEN && export NETBOX_TOKEN      # paste the WRITE token
ansible-playbook playbooks/00_seed_netbox.yml
```

Then switch to the read-only token for everything else:

```
read -rs NETBOX_TOKEN && export NETBOX_TOKEN      # paste the READ-ONLY token
ansible-inventory --graph                         # gw1 and gw2 should appear
```

### 4. Configure the gateways

Preview first: check mode changes nothing and prints the commands it would send.

```
ansible-playbook playbooks/site.yml --check
ansible-playbook playbooks/site.yml               # apply
ansible-playbook playbooks/site.yml               # run again: changed=0
ansible-playbook playbooks/99_validate.yml        # show interfaces, NAT, zones, VRRP
```

You can also run the steps one by one: `10_base.yml` to `50_vrrp.yml`.

### 5. Change something in NetBox

Edit an address of gw1 or gw2 in NetBox, then:

```
ansible-playbook playbooks/20_interfaces.yml --check --limit gw1
```

Ansible shows the `delete` and `set` commands for the change. Run it without
`--check` to apply.

## How it works

- **NetBox is the source of truth.** The virtual machines (platform `vyos`,
  role `edge-gateway`), their interfaces and IP addresses, and a config context
  with the gateway policy. A VM's local context overrides the shared policy
  (gw1's VRRP priority).
- **NetBox is the inventory.** `inventories/lab/netbox.yml` asks NetBox at run
  time; there is no hosts file.
- **One mapping layer.** `group_vars/platforms_vyos.yml` is the only place that
  knows how NetBox data is shaped; the playbooks use the `gw_*` names.
- **Desired state.** The playbooks use vyos.vyos resource modules. `replaced`
  makes a section match NetBox exactly, so anything not declared is removed.
  Every playbook prints the exact VyOS commands it sends.
- **Management is protected.** The management interface (eth2) is never
  configured by the playbooks, and the firewall keeps a MGMT zone open for SSH.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Unable to parse netbox.yml as an inventory source` | NetBox not seeded yet, or `NETBOX_API` / `NETBOX_TOKEN` not set in this shell. `ansible-inventory --graph -vvv` shows the real reason. |
| NetBox 4.5+ token (`nbt_...`) rejected | These tokens are sent as Bearer; `netbox.yml` already handles both token formats. |
| `Found variable using reserved name: serial / tags` | Harmless: NetBox fields with those names. |
| Host key mismatch after rebuilding a router | `ssh-keygen -R <router address>`, then run again. |
| Ping from the control node to the LAN fails | By design: the firewall has no MGMT-to-LAN policy. Test from a LAN host. |

## Lab defaults vs production

This lab favours a smooth first run. Before using the ideas in production:

- Use your own key management (SSH agent, short-lived SSH certificates)
  instead of a passphrase-less key.
- Manage `known_hosts` deliberately instead of trusting on first use.
- Keep NetBox tokens in a secrets store; never commit them.
- Run Ansible from a pipeline with review, not from a laptop. That's the next post.
