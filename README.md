# Scan Your Local Network for Open Ports using Nmap

## Objective

The objective of this project is to learn how to discover devices and open ports on a local network using Nmap and understand network service exposure.

---

## Tools Used

- Nmap 7.99
- Windows 11
- Command Prompt
- Zenmap (GUI for Nmap)

---

## What is Nmap?

Nmap (Network Mapper) is a free and open-source network scanning tool used to discover devices connected to a network and identify open ports and services running on those devices.

---

## Step 1: Find Network Information

### Command Used

```cmd
ipconfig
```

### Result

- IPv4 Address: `192.168.1.7`
- Default Gateway (Router): `192.168.1.1`
- Network Range: `192.168.1.0/24`

### Screenshot

![IP Configuration](ipconfig.png)

---

## Step 2: Discover Active Devices on the Network

### Command Used

```cmd
nmap -sn 192.168.1.0/24
```

### Purpose

- Scan the local network
- Identify devices that are currently online

### Screenshot

![Network Scan](network-scan.png)

### Devices Found

| IP Address | Description |
|------------|-------------|
| 192.168.1.1 | Router |
| 192.168.1.2 | Active Device |
| 192.168.1.3 | Active Device |
| 192.168.1.4 | Active Device |
| 192.168.1.5 | Amazon Device |
| 192.168.1.6 | Active Device |
| 192.168.1.7 | Local Computer |

**Total Active Hosts Found:** 6

---

## Step 3: Scan Open Ports on the Local Computer

### Command Used

```cmd
nmap 192.168.1.7
```

### Purpose

- Identify open TCP ports on the local machine
- Understand which services are exposed on the network

### Screenshot

![Port Scan](port-scan.png)

### Open Ports Found

| Port | State | Service |
|------|--------|---------|
| 135 | Open | MSRPC |
| 139 | Open | NetBIOS Session Service |
| 445 | Open | Microsoft-DS |
| 3306 | Open | MySQL |
| 5357 | Open | WSDAPI |

Several other ports were reported as **filtered** by the firewall.

---

## Understanding the Results

### Open Ports

Open ports indicate that a service is actively listening for incoming network connections.

Examples:

- **Port 135** – Windows Remote Procedure Call (MSRPC)
- **Port 139** – NetBIOS Session Service
- **Port 445** – Windows File Sharing (SMB)
- **Port 3306** – MySQL Database Service
- **Port 5357** – Windows Device Discovery Service

### Filtered Ports

Filtered ports are protected by a firewall, preventing Nmap from determining whether the port is open or closed.

---

## Outcome

Through this project, I learned:

- Basic network reconnaissance using Nmap
- How to identify devices connected to a local network
- How to discover open ports and running services
- The difference between open, closed, and filtered ports
- Basic concepts of network service exposure and security awareness

---

## Conclusion

Nmap is an effective tool for discovering hosts and identifying open ports within a local network. This exercise provided practical experience in network scanning and helped build a foundational understanding of network security and service exposure.

---
