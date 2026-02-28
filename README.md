# 🐉 Kali Linux Virtualization & Security Testing Lab

A hands-on cybersecurity lab built inside Oracle VirtualBox on a Windows 11 host, featuring a fully configured Kali Linux environment used for ethical penetration testing, network scanning, and packet analysis.

---

## 📋 Project Overview

This project documents the setup and use of a professional-grade security testing lab. The lab was built from scratch — from VM provisioning and OS installation through performance benchmarking, network reconnaissance with Nmap, and live traffic analysis with Wireshark. All testing was conducted ethically on local/simulated targets within the isolated virtual environment.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization platform (Windows 11 host) |
| Kali Linux | Security-focused Linux OS (guest VM) |
| Nmap | Network/port scanner |
| Wireshark | Packet capture and traffic analysis |
| sysbench | CPU/system performance benchmarking |
| VirtualBox Guest Additions | Shared folders, display optimization |

---

## 💻 Virtual Machine Specifications

| Setting | Value |
|---|---|
| Host OS | Windows 11 |
| Guest OS | Kali Linux (Debian 64-bit) |
| RAM Allocated | 4096 MB (4GB) |
| CPU Cores | 2 |
| Storage | 50 GB (VDI, Dynamically Allocated) |
| Video Memory | 128 MB |
| Paravirtualization | KVM |
| Hardware Acceleration | VT-x / AMD-V + Nested Paging |

---

## 🗂️ Project Structure

```
kali-security-lab/
│
├── README.md
├── capture.pcapng                    ← Wireshark packet capture file
│
├── screenshots/
│   ├── 01_vm_creation_specs.png      ← VM config: name, RAM, storage
│   ├── 02_cpu_cores_config.png       ← 2 CPU cores assigned
│   ├── 03_hardware_acceleration.png  ← VT-x + Nested Paging enabled
│   ├── 04_kali_desktop.png           ← Kali booted inside VirtualBox
│   ├── 05_shared_folder_config.png   ← Shared folder setup in VirtualBox
│   ├── 06_shared_folder_kali.png     ← sf_KaliShare visible in Kali terminal
│   ├── 07_snapshot_baseline.png      ← Clean-Baseline snapshot saved
│   ├── 08_sysbench_default.png       ← Benchmark: default settings
│   ├── 09_sysbench_optimized.png     ← Benchmark: optimized (2 threads)
│   ├── 10_nmap_scan.png              ← Nmap port scan in progress
│   ├── 11_nmap_results.png           ← Nmap results summary
│   ├── 12_wireshark_capture.png      ← 500+ packets captured
│   ├── 13_wireshark_http_filter.png  ← Unencrypted HTTP traffic identified
│   ├── 14_open_services.png          ← Listening ports and services
│   └── 15_vuln_scan.png              ← Nmap vulnerability script output
│
└── outputs/
    └── nmap_scan_results.txt         ← Full Nmap scan output (saved from Kali)
```

---

## 🏗️ Part 1 — VM Setup & Configuration

**Objective:** Provision a virtual machine with optimal resource allocation without impacting host performance.

The VM was created in VirtualBox with manually tuned settings to balance performance and stability. Hardware acceleration was enabled at the hypervisor level to offload virtualization overhead from the CPU, and display memory was maximized for a smooth desktop experience inside the guest OS.

**Key configurations applied:**
- 4GB RAM isolated to guest (leaving host headroom)
- 2 CPU cores with PAE/NX enabled
- KVM paravirtualization for reduced overhead
- VT-x / AMD-V with Nested Paging for hardware-level acceleration
- 3D Acceleration enabled via 128MB video memory

📸 See: `screenshots/01_vm_creation_specs.png`, `screenshots/02_cpu_cores_config.png`, `screenshots/03_hardware_acceleration.png`

---

## 🐧 Part 2 — Kali Linux Installation

**Objective:** Install and boot a fully functional Kali Linux environment inside the VM.

Kali was installed using the official Graphical Installer from the 64-bit ISO. The guided partitioner was used to allocate the full 50GB virtual disk to the OS. After installation, VirtualBox Guest Additions were compiled and installed inside the guest to enable shared folders, clipboard sharing, and dynamic screen resizing.

📸 See: `screenshots/04_kali_desktop.png`

---

## 📂 Part 3 — Shared Folders & Snapshots

**Objective:** Enable seamless data transfer between host and guest, and implement rollback capability.

**Shared Folder:**
A persistent shared folder (`KaliShare`) was mounted between the Windows 11 host and the Kali VM, accessible inside Kali at `/media/sf_KaliShare`. This was used to transfer scan results and capture files out of the VM for documentation.

**Snapshot:**
A `Clean-Baseline` snapshot was taken immediately after installation and before any tools were run. This allows instant rollback to a known-good state between testing sessions — a best practice in any lab environment.

📸 See: `screenshots/05_shared_folder_config.png`, `screenshots/06_shared_folder_kali.png`, `screenshots/07_snapshot_baseline.png`

---

## ⚡ Part 4 — Performance Benchmarking (sysbench)

**Objective:** Measure and quantify the impact of hardware acceleration and multi-core configuration on VM performance.

`sysbench` was used to run CPU stress benchmarks under default and optimized configurations. Results were compared to calculate a measurable performance improvement.

**Benchmark Commands:**

```bash
# Default single-thread run
sysbench cpu run

# Optimized multi-thread run
sysbench cpu --threads=2 run
```

**Results:**

| Configuration | Events/Second |
|---|---|
| Default (1 thread) | *(6060.38)* |
| Optimized (2 threads) | *(13151.41)* |
| **Improvement** | **~(117)%** |

📸 See: `screenshots/08_sysbench_default.png`, `screenshots/09_sysbench_optimized.png`

---

## 🔍 Part 5 — Network Scanning with Nmap

**Objective:** Conduct ethical port scanning to identify open services, running software versions, and potential vulnerabilities on simulated targets.

**Scans Performed:**

```bash
# Service version detection across 1000 ports
nmap -sV -O localhost

# Explicit scan of ports 1-1000
nmap -p 1-1000 -sV localhost

# Save results to file
nmap -p 1-1000 -sV localhost -oN nmap_scan_results.txt

# Vulnerability script scan
nmap --script vuln localhost
```

**Findings:**
- Scanned 1,000+ ports across the target
- Identified open services and associated software versions
- Vulnerability scripts flagged potential weak configurations for remediation

Full scan output is saved in `outputs/nmap_scan_results.txt`.

📸 See: `screenshots/10_nmap_scan.png`, `screenshots/11_nmap_results.png`, `screenshots/15_vuln_scan.png`

---

## 📡 Part 6 — Packet Analysis with Wireshark

**Objective:** Capture and analyze live network traffic to identify anomalies including unencrypted data transmission and unauthorized access patterns.

**Capture Process:**

Traffic was generated using `ping` and `curl` while Wireshark captured all packets on the active network interface. The capture was stopped after 500+ packets were collected, then filtered and analyzed for security issues.

**Filters Applied:**

| Filter | Purpose | Finding |
|---|---|---|
| `tcp` | Review TCP connections | Active sessions identified |
| `http` | Isolate unencrypted web traffic | Plaintext HTTP data visible ⚠️ |
| `icmp` | Review ping/reachability traffic | Normal behavior confirmed |

**Security Findings:**
- **Weak Encryption Risk:** Unencrypted HTTP traffic was captured and readable in plaintext — data exposed in transit. Mitigation: enforce HTTPS / TLS on all services.
- **Open Services:** `ss -tulnp` revealed services listening on unexpected ports — reviewed and documented for hardening.

Packet capture saved as `capture.pcapng` for full analysis.

📸 See: `screenshots/12_wireshark_capture.png`, `screenshots/13_wireshark_http_filter.png`, `screenshots/14_open_services.png`

---

## ✅ Key Outcomes

- Provisioned a fully functional Kali Linux VM with optimized hardware settings on a Windows 11 host
- Enabled hardware acceleration, shared folders, and snapshot-based rollback for a production-grade lab workflow
- Measured VM performance improvement via sysbench benchmarking before and after tuning
- Scanned 1,000+ ports using Nmap, identifying open services and running vulnerability detection scripts
- Captured and analyzed 8000+ packets in Wireshark, identifying unencrypted HTTP traffic as a risk vector
- Documented all findings with remediation recommendations

---

## 🚀 How to Reproduce This Lab

1. Download and install **[Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)**
2. Download the **[Kali Linux ISO](https://www.kali.org/get-kali/#kali-installer-images)** (64-bit Installer)
3. Create a new VM with the specs listed in the table above
4. Install Kali using the Graphical Installer
5. Install Guest Additions inside Kali:
```bash
sudo apt update && sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11
```
6. Take a snapshot named `Clean-Baseline`
7. Run the Nmap and Wireshark tests documented above

---

## ⚠️ Ethical Disclaimer

All penetration testing and network scanning conducted in this project was performed exclusively on local virtual machines and loopback interfaces within an isolated lab environment. No external systems, networks, or devices were targeted. This project is strictly for educational purposes.

---

## 📄 License

This project is for educational purposes as part of a cybersecurity coursework lab.
