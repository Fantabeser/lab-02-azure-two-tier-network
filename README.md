# 🔐 Secure 2-Tier Web Application on Azure

**Azure Virtual Network · Subnets · Linux Virtual Machines · Network Security Groups**

### 🎥 Watch me build this lab!
👉 [Watch the video walkthrough on Loom](https://www.loom.com/share/3bfd7b5768c8408298688de823f89fe3)

| | |
|---|---|
| **Cloud** | Microsoft Azure |
| **Services** | Virtual Network, Virtual Machines, Network Security Groups, Public IP |
| **Operating system** | Ubuntu Server 24.04 LTS |
| **Access** | SSH with key pair authentication |
| **Author** | Fanta Amouzougan |

---

## Overview

I designed and deployed a 2-tier application environment on Azure infrastructure. The web tier sits in a public subnet and is reachable from the internet. The database tier sits in a private subnet with no public IP address, so the only way to reach it is from inside the network.

This separation is a core pattern in production cloud environments. Keeping the database off the internet removes it as a direct target, and network security rules control which internal traffic can reach it.

**Skills demonstrated**

- Virtual network design and subnet segmentation
- Linux virtual machine deployment and SSH key authentication
- Private-only server deployment (no public IP)
- Jump host access pattern for reaching private resources
- Network Security Group (NSG) rule configuration

---

## 🏗️ Architecture

```
                         ┌───────────┐
                         │ Internet  │
                         └─────┬─────┘
                               │
┌──────────────────────────────┼──────────────────────────────┐
│ Azure Virtual Network        │                              │
│                              ▼                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  PUBLIC SUBNET                                      │   │
│   │  Web Server  ·  public IP                           │   │
│   └──────────────────────────┬──────────────────────────┘   │
│                              │  internal traffic only       │
│                              ▼                              │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  PRIVATE SUBNET                                     │   │
│   │  Database Server  ·  no public IP  ·  NSG           │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Traffic summary**

| From | To | Result |
|---|---|---|
| Internet | Web server | Allowed (HTTP and SSH) |
| Web server | Database server | Allowed (inside the virtual network) |
| Internet | Database server | No route: the server has no public IP |

**Security design**

The database server is protected by two independent layers:

| Layer | What it controls |
|---|---|
| No public IP address | Removes any path to the server from the internet |
| Network Security Group | Defines which internal traffic is allowed to reach the server |

---

## Prerequisites

- Active Azure subscription
- A terminal with an SSH client (macOS/Linux Terminal, or Windows Terminal / PowerShell)
- A secure location to store a private key file

---

## Resource Configuration

| Resource | Name | Configuration |
|---|---|---|
| Resource group | `rg-lab02-[yourname]` | East US |
| Virtual network | `vnet-lab02` | `10.0.0.0/16` |
| Public subnet | `snet-web` | `10.0.1.0/24` |
| Private subnet | `snet-db` | `10.0.2.0/24` |
| Web server | `vm-web-01` | Ubuntu 24.04 LTS · Standard_B1s · public IP (Standard) |
| Database server | `vm-db-01` | Ubuntu 24.04 LTS · Standard_B1s · private IP only (`10.0.2.4`) |
| SSH key pair | `key-lab02` | Shared by both servers |

The `/16` address space provides about 65,000 addresses. Each `/24` subnet holds 256, so the web tier uses `10.0.1.x` and the database tier uses `10.0.2.x`, making it clear which tier any address belongs to.

---

## 🚀 Build Steps

### 1. Network foundation

Created the virtual network `vnet-lab02` with address space `10.0.0.0/16` and two subnets:

| Subnet | Range | Purpose |
|---|---|---|
| `snet-web` | `10.0.1.0/24` | Public tier |
| `snet-db` | `10.0.2.0/24` | Private tier |

The network is built first because every virtual machine must be placed into a subnet at creation.

### 2. Web server

Deployed `vm-web-01` into `snet-web`:

| Setting | Value | Reason |
|---|---|---|
| Image | Ubuntu Server 24.04 LTS | Lightweight, long-term-support Linux server |
| Size | Standard_B1s | Low-cost burstable size |
| Authentication | SSH key pair (`key-lab02`) | Stronger than password login |
| Inbound ports | HTTP (80), SSH (22) | Web traffic and administration |
| Public IP | Standard | Makes the server reachable from the internet |

### 3. Database server

Deployed `vm-db-01` into `snet-db` using the same image, size, and key pair, with one critical difference: **no public IP address**. The server receives only a private address (`10.0.2.4`) inside the virtual network.

### 4. Connectivity validation

Because the database server has no public IP, it can't be reached directly from an outside machine. I connected to the web server first and tested the database server from inside the network:

```bash
# Connect to the web server
ssh -i key-lab02.pem azureuser@<web-server-public-ip>

# From the web server, test the database server
ping 10.0.2.4
```

Replies from `10.0.2.4` confirmed both servers communicate over the private network.

### 5. Network Security Group rule

Added an inbound rule to the database server's NSG naming the web subnet as an allowed source:

| Field | Value |
|---|---|
| Name | `Allow-Web-Subnet` |
| Source | `10.0.1.0/24` (web subnet) |
| Destination ports | `*` |
| Action | Allow |
| Priority | 100 |

NSG rules are evaluated from the lowest priority number upward, and the first match wins. Priority 100 places this rule ahead of Azure's built-in default rules (65000 and above).

---

## Troubleshooting

| Issue | Resolution |
|---|---|
| Ping to the database server fails | Confirm `vm-db-01` is in `snet-db` and both servers are in `vnet-lab02` |
| SSH to the database server fails from an outside machine | Expected behavior: it has no public IP. Connect through the web server. |
| `Permissions 0644 for 'key-lab02.pem' are too open` | Run `chmod 400 key-lab02.pem` |

---

## 🛡️ Production Hardening

Azure includes a built-in rule (`AllowVnetInBound`, priority 65000) that permits all traffic between resources in the same virtual network. That means the database server already accepts traffic from the entire network, not only the web subnet. To harden this environment for production:

| Area | Current configuration | Production configuration |
|---|---|---|
| Database access | All ports allowed from the web subnet | Allow only the database port (for example, `5432` for PostgreSQL), then add an explicit **Deny** rule for the rest of the network |
| Administrative SSH | Open to any internet address | Restricted to a known IP, or replaced with **Azure Bastion** |
| Reaching the private server | Jump through the web server | **Azure Bastion** or **Just-in-Time VM access** |

---

## Key Concepts

| Concept | Meaning |
|---|---|
| **IaaS** | Infrastructure as a Service: Azure runs the physical hardware; I manage the network, servers, and operating system |
| **Virtual Network (VNet)** | A private, isolated network in Azure |
| **Subnet** | A segment of the VNet's address range, used to separate tiers |
| **CIDR notation** | Compact IP range format: `/16` ≈ 65,000 addresses, `/24` = 256 |
| **Public IP / Private IP** | An internet-routable address vs. one reachable only inside the VNet |
| **Network Security Group** | A firewall of allow and deny rules attached to a VM or subnet |
| **SSH key pair** | A public key on the server and a private key held locally, used instead of a password |
| **Jump host** | A public server used as a controlled entry point to private servers |
| **Defense in depth** | Layering independent protections so a single failure doesn't expose the system |

---

## Cleanup

1. Search **Resource groups** → `rg-lab02-[yourname]` → **Delete resource group**.
2. Type the resource group name to confirm.
3. Check **Cost Management + Billing** the next day to confirm charges have stopped.

Deleting the resource group removes the virtual machines, disks, network interfaces, public IP, NSGs, and virtual network in one action. That is why every resource in this project was deployed into a single resource group.

---

## 👩🏾‍💻 Author

**Fanta Amouzougan**

- GitHub: [github.com/Fantabeser](https://github.com/Fantabeser)
- LinkedIn: [linkedin.com/in/fanta-amouzougan-bb5b78252](https://www.linkedin.com/in/fanta-amouzougan-bb5b78252)

---

## References

- [Azure Virtual Network overview](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview)
- [Network security groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
- [Create a Linux VM in the Azure portal](https://learn.microsoft.com/azure/virtual-machines/linux/quick-create-portal)
- [Connect to a Linux VM with SSH](https://learn.microsoft.com/azure/virtual-machines/linux-vm-connect)
- [Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-overview)
