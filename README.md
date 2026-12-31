# Home SOC Lab

A small, isolated security operations center (SOC) lab built with VirtualBox, Wazuh, Kali Linux, and Ubuntu Server. The goal is to learn how defenders collect endpoint events, investigate alerts, and explain what the evidence shows.

## Lab architecture

| System | Role | Current setup |
|---|---|---|
| Wazuh 5.0.0 OVA | Monitoring server and dashboard | VirtualBox VM; 4 vCPUs, 8 GB RAM, 50 GB virtual disk |
| Kali Linux | Controlled test source | Existing VirtualBox VM; host-only networking still needs to be confirmed |
| Ubuntu Server 24.04.5 LTS | Monitored target | VirtualBox VM; 1 vCPU, 2 GB RAM, 20 GB virtual disk; OpenSSH installed; NAT and host-only interfaces configured |

The Wazuh dashboard is accessed from the host at `https://127.0.0.1:8443` using a VirtualBox NAT port-forward bound to the host's loopback address. A VirtualBox host-only network is configured for private communication between the host and lab VMs. This is a local virtual network, not a VPN. The host-only adapter uses `192.168.56.1/24` with DHCP enabled. Keep the VMs' NAT adapters for internet access and use host-only adapters for lab communication. Current observed host-only addresses: Wazuh `192.168.56.101`; Ubuntu target `192.168.56.102`. Ubuntu successfully pinged Wazuh with 4 replies and 0% packet loss.

## Progress

### Completed

- Imported the Wazuh 5.0.0 virtual appliance into VirtualBox.
- Set Wazuh to 4 vCPUs and 8 GB RAM.
- Changed Wazuh's network adapter to NAT and configured a loopback-only dashboard port-forward on `127.0.0.1:8443`.
- Set the Wazuh VM graphics controller to VMSVGA and enabled its UTC hardware clock.
- Started Wazuh, changed the default `wazuh-user` password, and signed in to the dashboard.
- Confirmed the VirtualBox host-only adapter exists with IPv4 prefix `192.168.56.1/24` and DHCP enabled.
- Configured the Wazuh VM with a host-only adapter; observed host-only address `192.168.56.101`. Its NAT adapter is retained.
- Added a host-only adapter to Ubuntu and enabled DHCP for `enp0s8` in `/etc/netplan/50-cloud-init.yaml`; observed host-only address `192.168.56.102`. Its NAT adapter is retained.
- Verified Ubuntu-to-Wazuh host-only connectivity with `ping -c 4 192.168.56.101` (4 packets received, 0% packet loss).
- Created an Ubuntu Server 24.04.5 LTS VM with a 1 vCPU, 2 GB RAM, and 20 GB virtual disk.
- Installed Ubuntu Server and OpenSSH on the Ubuntu target VM.

### Not done yet

- Confirm Kali's host-only adapter configuration and check that all three VMs can communicate on the host-only network.
- Enroll Ubuntu as a Wazuh agent and confirm agent connectivity.
- Install and enroll the Wazuh agent on Ubuntu.
- Connect Kali as a controlled test source.
- Generate safe, authorized test activity and investigate the resulting events in Wazuh.
- Add sanitized screenshots and short case notes as evidence of the work.

## First observation

The dashboard initially showed one active agent. That is the agent built into the Wazuh appliance monitoring the Wazuh server itself; Ubuntu and Kali have not been enrolled as agents.

## Planned workflow

1. Verify host-only connectivity between Wazuh and Ubuntu, then configure and verify Kali on the same network.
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
