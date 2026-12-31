# Home SOC Lab

A small, isolated security operations center (SOC) lab built with VirtualBox, Wazuh, Kali Linux, and Ubuntu Server. The goal is to learn how defenders collect endpoint events, investigate alerts, and explain what the evidence shows.

## Lab architecture

| System | Role | Current setup |
|---|---|---|
| Wazuh 5.0.0 OVA | Monitoring server and dashboard | VirtualBox VM; 4 vCPUs, 8 GB RAM, 50 GB virtual disk |
| Kali Linux | Controlled test source | Existing VirtualBox VM; not yet connected to the lab network |
| Ubuntu Server 24.04.5 LTS | Monitored target | VirtualBox VM; 1 vCPU, 2 GB RAM, 20 GB virtual disk; OpenSSH server installed |

The Wazuh dashboard is accessed from the host at `https://127.0.0.1:8443` using a VirtualBox NAT port-forward bound to the host's loopback address. The VMs are not yet joined to a shared private lab network.

## Progress

### Completed

- Imported the Wazuh 5.0.0 virtual appliance into VirtualBox.
- Set Wazuh to 4 vCPUs and 8 GB RAM.
- Changed Wazuh's network adapter to NAT and configured a loopback-only dashboard port-forward on `127.0.0.1:8443`.
- Set the Wazuh VM graphics controller to VMSVGA and enabled its UTC hardware clock.
- Started Wazuh, changed the default `wazuh-user` password, and signed in to the dashboard.
- Created an Ubuntu Server 24.04.5 LTS VM with a 1 vCPU, 2 GB RAM, and 20 GB virtual disk.
- Installed Ubuntu Server and OpenSSH on the Ubuntu target VM.

### Not done yet

- Create a shared private VirtualBox network for the lab VMs.
- Install and enroll the Wazuh agent on Ubuntu.
- Connect Kali as a controlled test source.
- Generate safe, authorized test activity and investigate the resulting events in Wazuh.
- Add sanitized screenshots and short case notes as evidence of the work.

## First observation

The dashboard initially showed one active agent. That is the agent built into the Wazuh appliance monitoring the Wazuh server itself; Ubuntu and Kali have not been enrolled as agents.

## Planned workflow

1. Connect the VMs through a private lab network.
2. Enroll the Ubuntu target with Wazuh.
3. Generate ordinary, controlled test events from Kali against the Ubuntu VM.
4. Review the events in Wazuh and write a short investigation note: what happened, what evidence appeared, and what a defender would check next.

## Safety and privacy

- Use only VMs and systems owned or explicitly authorized for this lab.
- Keep test activity inside the lab network.
- Never commit passwords, enrollment tokens, private keys, or credential files.
- Share screenshots only after checking that they contain no secrets or personal information.
- Do not upload VM disks or installer images; they are large and are not needed to document the project.

## Notes

This repository documents the lab setup and learning outcomes. It does not contain credentials or VM images. Add each completed exercise under `docs/` with a brief explanation and sanitized evidence.
