# CNIT381 Final - Ansible Network Automation

Three ISR4331 routers (EIGRP AS 100) and two 3560 switches (VLANs + trunks), configured in six playbooks.

## Project layout

```
cnit381-final/
├── README.md
├── .gitignore
├── ansible.cfg          # points Ansible at inventory.ini
├── inventory.ini        # all 5 devices + login settings
├── playbooks/
│   ├── 01_verify_connectivity.yml
│   ├── 02_base_config.yml
│   ├── 03_eigrp_config.yml
│   ├── 04_vlan_config.yml
│   ├── 05_services_config.yml
│   └── 06_backup_config.yml
└── backups/             # filled by 06 - one .cfg per device
```

Each playbook holds its own settings in a `vars:` section at the top.

## Addressing

| Device | Management IP |
|---|---|
| Router1 | 192.168.100.5 (G0/0/0) |
| Router2 | 192.168.100.10 (G0/0/0) |
| Router3 | 192.168.100.15 (G0/0/0) |
| Switch1 | 192.168.100.20 (VLAN 99) |
| Switch2 | 192.168.100.25 (VLAN 99) |

| Link | Subnet | Addresses |
|---|---|---|
| Router1 S0/1/0 – Router2 S0/1/0 | 10.0.12.0/30 | .1 / .2 (Router2 is DCE) |
| Router2 S0/1/1 – Router3 S0/1/0 | 10.0.23.0/30 | .1 / .2 (Router2 is DCE) |
| Switch1 Gi0/1 – Switch2 Gi0/1 | trunk | VLANs 10, 20, 99 (native 99) |
| Switch2 Fa0/1 – Router1 G0/0/0 | trunk | router-on-a-stick |

Loopbacks: Router*N* has 172.16.*N*1.1, 172.16.*N*2.1, 172.16.*N*3.1 (/24), all advertised in EIGRP.

VLANs: 10 DATA (192.168.10.0/24, gw 192.168.10.1), 20 VOICE (192.168.20.0/24, gw 192.168.20.1), 99 MANAGEMENT.

## Run

```
ansible-galaxy collection install cisco.ios ansible.netcommon
pip install paramiko

ansible-playbook playbooks/01_verify_connectivity.yml
ansible-playbook playbooks/02_base_config.yml
ansible-playbook playbooks/03_eigrp_config.yml
ansible-playbook playbooks/04_vlan_config.yml
ansible-playbook playbooks/05_services_config.yml
ansible-playbook playbooks/06_backup_config.yml   # run last
```