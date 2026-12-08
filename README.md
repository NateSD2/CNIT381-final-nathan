# CNIT381 Final Project - Network Automation with Ansible

## Team

- Nathan

## Project Description

This project uses Ansible to configure a small Cisco lab of three routers and two switches. The playbooks
verify connectivity, apply base settings, EIGRP routing, build VLANs and trunks, configure network
services (NTP and logging), and back up every device's configuration. All devices are managed over SSH from an
Ubuntu controller on the 192.168.100.0/24 management network.

## How to Run the Playbooks

From the project folder, with the Ansible virtual environment active:

```
source ~/ansible-venv/bin/activate
ansible-playbook playbooks/01_verify_connectivity.yml
ansible-playbook playbooks/02_base_config.yml
ansible-playbook playbooks/03_eigrp_config.yml
ansible-playbook playbooks/04_vlan_config.yml
ansible-playbook playbooks/05_services_config.yml
ansible-playbook playbooks/06_backup_config.yml
```

Run them in order. 06 should be run last so the backups capture the finished configuration.

## What Each Playbook Does

1. **01_verify_connectivity.yml** - Logs in to all five devices and confirms Ansible can reach them with privilege level 15, without changing anything.
2. **02_base_config.yml** - Sets hostnames, a login banner, interface descriptions, and the IP addresses on the router serial links.
3. **03_eigrp_config.yml** - Creates three loopbacks on each router and configures EIGRP AS 100 so the routers form neighbors and share routes.
4. **04_vlan_config.yml** - Creates VLANs 10, 20 and 99 on both switches, configures the Switch1-Switch2 trunk and the trunk up to Router1, and adds Router1 subinterfaces for inter-VLAN routing.
5. **05_services_config.yml** - Configures the NTP server (time.google.com, 216.239.35.0) and sets `logging buffered 16384` on every device.
6. **06_backup_config.yml** - Saves each device's running configuration into the `backups/` folder, one file per device.

## RESTCONF Script and Pipeline

- **RESTCONF script:** `restconf/restconf-get.py` uses Python `requests` to send a RESTCONF GET to Switch1 (`/restconf/data/ietf-interfaces:interfaces`) and prints the interface list as JSON. A matching PUT, sent from Postman, created Loopback1 on the switch.

- **Pipeline:** `config-pipeline/` holds the network intent (`devices.yml`), a Jinja template and `generate.py`, which rejects duplicate or invalid IPs and renders a config for each device. It runs in Docker and in GitHub Actions (`.github/workflows/network-ci.yml`) on every push, so a bad IP fails the build.