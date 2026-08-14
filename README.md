# 🔒 Cybersecurity Lab Environment

**Building an isolated virtual environment for cybersecurity, networking, and ethical hacking practice**

---

## 📋 Project Overview

This repository documents my cybersecurity lab environment, created as part of my cybersecurity training and practical learning.

The lab uses virtualization to create a controlled environment where cybersecurity concepts can be studied and tested safely without interacting with unauthorized or production systems.

The project currently covers **Phase 1 — Kali Linux Lab Setup**, including virtualization, network configuration, connectivity testing, and establishing a clean baseline for future security exercises.

> 📝 **Note:** This lab is intended strictly for educational purposes. Testing is performed only against virtual machines and systems that I own or have explicit authorization to use.

---

## 🎯 Objectives

The main objectives of this lab are to:

* Build an isolated cybersecurity testing environment
* Learn virtualization and virtual machine management
* Configure Linux networking
* Understand network isolation and segmentation
* Practice cybersecurity tools in a controlled environment
* Prepare the environment for future penetration-testing exercises

---

## 💻 Lab Environment

| Component             | Configuration        |
| --------------------- | -------------------- |
| **Host Machine**      | HP Laptop 15-dy2xxx  |
| **Host OS**           | Windows 11           |
| **Processor**         | core i7 11th gen     |
| **RAM**               | 12 GB                |
| **Hypervisor**        | Oracle VirtualBox    |
| **Attacker VM**       | Kali Linux           |
| **Kali Architecture** | amd64                |
| **Network**           | Isolated NAT Network |

---

## 🌐 Network Configuration

| Setting          | Configuration |
| ---------------- | ------------- |
| **Network Type** | NAT Network   |
| **Subnet**       | `10.0.0.0/24` |
| **Gateway**      | `10.0.0.1`    |
| **Kali IP**      | `10.0.0.2`    |

> ℹ️ **Purpose:** The virtual network provides a controlled environment for communication between lab machines while separating the lab from normal host-network activity.

---

## 🛠️ Phase 1 — Kali Linux Setup

### 1. Virtualization Environment

Installed and configured Oracle VirtualBox as the virtualization platform for the cybersecurity lab.

Tasks included:

* Installing VirtualBox
* Configuring VM storage
* Allocating CPU and RAM resources
* Creating the virtual network
* Preparing the Kali Linux virtual machine

---

### 2. Kali Linux Installation

Kali Linux was imported as the primary cybersecurity workstation.

Configuration included:

* Importing the Kali Linux virtual machine
* Verifying the downloaded image
* Configuring VM resources
* Starting the virtual machine
* Updating initial credentials
* Confirming successful system boot

---

### 3. Network Configuration

The Kali VM was connected to the isolated lab network.

The network configuration was tested by checking:

```bash
ip addr
```

and:

```bash
ping 10.0.0.1
```

Internet connectivity was also tested where required.

---

### 4. Static IP Configuration

Kali Linux was configured with a static IP address:
```text
IP Address: 10.0.0.2
Subnet:     255.255.255.0
Gateway:    10.0.0.1
DNS:        10.0.0.1
```

This provides a predictable address for the Kali machine when additional lab machines are introduced.

<img width="1366" height="691" alt="image" src="https://github.com/user-attachments/assets/ba84ff33-ab5d-4af4-a2d1-719ea2627835" />

---

### 5. Connectivity Testing

The configuration was verified using standard networking commands.

Example:

```bash
ip addr
```

```bash
ip route
```

```bash
ping 10.0.0.1
```

```bash
ping google.com
```

These tests were used to verify the network interface, routing, gateway connectivity, and DNS resolution.

<img width="1366" height="691" alt="image" src="https://github.com/user-attachments/assets/2c9c91ab-d5d1-44ed-93a3-bc91d9eae220" />

---

### 6. Baseline Snapshot

After completing the initial configuration, a clean VirtualBox snapshot was created.

<img width="1366" height="691" alt="image" src="https://github.com/user-attachments/assets/96fe4259-b0f0-4cd8-85b1-0571a77705b2" />


The snapshot provides a known-good restore point before beginning future cybersecurity exercises.

---

## 📸 Visual Walkthrough

Screenshots documenting the setup are stored in the `docs/` directory.

### VirtualBox Configuration

*VirtualBox installation and initial configuration.*

### Lab Network

*Creation and configuration of the isolated cybersecurity network.*

### Kali Linux VM

*Kali Linux VM configuration and successful boot.*

### Network Configuration

*Kali Linux network interface and static IP configuration.*

### Connectivity Testing

*Verification of connectivity between the Kali VM and the lab gateway.*

### Baseline Snapshot

*Creation of the clean restore point for future exercises.*

---

## 🧰 Tools & Technologies

* **Kali Linux**
* **Oracle VirtualBox**
* **Windows 11**
* **Linux networking tools**
* **Virtual networking**
* **SHA256 verification**
* **Git & GitHub**

---

## 🎯 Skills Practiced

* Virtual machine configuration
* Linux system administration
* IP addressing and subnetting
* Static IP configuration
* Gateway and DNS configuration
* Network troubleshooting
* Virtual network isolation
* File integrity verification
* VM snapshots and recovery
* Technical documentation
* Safe cybersecurity lab management

---

## 📚 What I Learned

This phase gave me practical experience building the foundation of a cybersecurity lab.

I learned how virtualization can be used to create controlled environments for cybersecurity training and how virtual machines can communicate through an isolated network.

I also gained practical experience with Linux networking, including IP addressing, gateways, DNS configuration, routing, and connectivity testing.

Another important lesson was the value of creating clean VM snapshots before beginning security exercises. This makes it possible to quickly return to a known-good state if an experiment changes or breaks the environment.

### Key Takeaways

* Virtualization provides a practical way to build isolated cybersecurity environments.
* Understanding networking is essential for cybersecurity work.
* Static addressing makes lab environments easier to manage.
* Connectivity should be verified before beginning security testing.
* Snapshots provide a reliable recovery mechanism.
* Good documentation makes technical work easier to reproduce and troubleshoot.

---

## ⚠️ Problems & Troubleshooting

Incorrect NAT Network IP Configuration

During the initial setup of the virtual lab, the NAT Network was configured with an incorrect IPv4 prefix.

Incorrect configuration: 10.0.0.2/24

This caused the Kali Linux VM, which was also configured with 10.0.0.2/24, to be unable to communicate with the expected gateway at 10.0.0.1.

🔍 Troubleshooting

I verified the Kali network interface using:

ip addr

The interface was active and had the expected IP address:

eth0 → 10.0.0.2/24

I then checked the routing table:

ip route

The routing configuration showed:

default via 10.0.0.1 dev eth0

However, attempting to reach the gateway with:

ping -c 4 10.0.0.1

failed.

✅ Solution

After reviewing the VirtualBox NAT Network configuration, I identified that the network prefix had been incorrectly set to 10.0.0.2/24.

I corrected it to:

10.0.0.0/24

The final configuration was:

Network:  10.0.0.0/24
Gateway:  10.0.0.1
Kali:     10.0.0.2/24

After applying the correction, connectivity to the gateway was successfully restored.

💡 What I Learned

This challenge reinforced the importance of distinguishing between a network address and a host IP address when configuring virtual networks.

10.0.0.0/24 → Network
10.0.0.1 → Gateway
10.0.0.2 → Kali Linux host

The issue was a configuration mistake, but troubleshooting it helped me better understand how VirtualBox networking, IP addressing, and routing work together.
Review the interface configuration and confirm that the IP address, subnet mask, gateway, and DNS settings match the lab design.


## 🚀 Next Phase

### Phase 2 — 
> ⚠️ All testing will remain inside the isolated cybersecurity lab and will only target systems that are intentionally included for training purposes.

---



## ⚖️ Disclaimer

This repository is intended for **Educational and authorized cybersecurity training purposes only**.

All security testing is performed within an isolated laboratory environment against systems that I own or have explicit permission to test.

The techniques and tools documented here should not be used against systems, networks, accounts, or devices without authorization.

---

## 📈 Progress

* [x] Set up virtualization platform
* [x] Install/import Kali Linux
* [x] Create isolated virtual network
* [x] Configured Kali networking
* [x] Create clean VM snapshot
* [ ] Add additional lab machines
* [ ] Configure vulnerable test systems
* [ ] Practice network reconnaissance
* [ ] Document security testing exercises
* [ ] Complete final lab assessment

---

**Cybersecurity Lab — Practical Learning Environment**

*Built for learning, experimentation, and responsible cybersecurity practice.*
