# DHCP helper management with Ansible

The DHCP networks and their helper addresses are defined in git. The networks
are added to Infoblox, and the helpers are pushed to Cisco IOS switches. In an
emergency, DHCP can be moved onto a group of Cisco routers.

## Data

[`data/dhcp_helpers.json`](data/dhcp_helpers.json) maps each network to its
helper addresses. In production this file lives in its own git repo.

## Playbooks

**`sync_infoblox.yml`** adds each network to Infoblox DHCP. Run with `--check`
to preview the changes, for example as the first step of an AAP workflow with
an approval step.

**`helpers_normal.yml`** sets the helpers on the switches to the addresses in
git. It then ensures the emergency DHCP pools are not present on the routers.

**`helpers_emergency.yml`** creates a DHCP pool for every network on the
routers in the `dhcp_routers` group. It then points the switches at the
routers in that group, using their `dhcp_server_ip` addresses.

Both helper playbooks run `show ip route` on each switch to find its VLAN
subnets. They replace the helpers on each matching VLAN interface
([`tasks/apply_switch_helpers.yml`](tasks/apply_switch_helpers.yml)).

## Event-Driven Ansible

[`rulebooks/dhcp_data_changed.yml`](rulebooks/dhcp_data_changed.yml) launches
a workflow (check mode, approval, then run) when a
push to `main` changes `dhcp_helpers.json`. Gitea sends its push webhooks to
an AAP event stream, which passes them to a rulebook activation.

## Requirements

- An execution environment built from
  [`ee/execution-environment.yml`](ee/execution-environment.yml) or similar
- Infoblox credentials in `INFOBLOX_HOST`, `INFOBLOX_USERNAME` and `INFOBLOX_PASSWORD`,
  e.g. from an AAP [Infoblox NIOS credential type](https://github.com/zjpeterson/ansible-poc/blob/main/credential_types.md#infoblox-nios)
