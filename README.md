# Scan Your Local Network for Open Ports using Nmap

## Objective

To learn how to discover devices and open ports on a local network using Nmap and understand network service exposure.

## Tools Used

* Nmap 7.99
* Windows 11
* Command Prompt

## What is Nmap?

Nmap (Network Mapper) is a free network scanning tool used to identify devices connected to a network and discover open ports and services running on those devices.

## Step 1: Find Network Information

Command used:

```cmd
ipconfig
```

Result:

* IPv4 Address: 192.168.1.7
* Default Gateway (Router): 192.168.1.1
* Network Range: 192.168.1.0/24

## Step 2: Discover Active Devices on the Network

Command used:

```cmd
nmap -sn 192.168.1.0/24
```

Purpose:

* Scan the local network.
* Identify devices that are currently online.

Result:

| IP Address  | Description    |
| ----------- | -------------- |
| 192.168.1.1 | Router         |
| 192.168.1.2 | Active Device  |
| 192.168.1.3 | Active Device  |
| 192.168.1.4 | Active Device  |
| 192.168.1.5 | Amazon Device  |
| 192.168.1.7 | Local Computer |

Total active hosts discovered: 6

## Step 3: Scan Open Ports on Local Computer

Command used:

```cmd
nmap 192.168.1.7
```

Purpose:

* Identify open TCP ports on the local machine.

Results:

| Port | State | Service                 |
| ---- | ----- | ----------------------- |
| 135  | Open  | MSRPC                   |
| 139  | Open  | NetBIOS Session Service |
| 445  | Open  | Microsoft-DS            |
| 3306 | Open  | MySQL                   |
| 5357 | Open  | WSDAPI                  |

Several other ports were reported as filtered by the firewall.

## Understanding the Results

### Open Ports

Open ports indicate that a service is actively listening for network connections.

Examples:

* Port 445: Windows file sharing service.
* Port 3306: MySQL database service.
* Port 5357: Windows device discovery service.

### Filtered Ports

Filtered ports are protected by a firewall, preventing Nmap from determining whether they are open or closed.

## Outcome

* Learned basic network reconnaissance using Nmap.
* Identified devices connected to the local network.
* Discovered open ports and services running on a host machine.
* Understood the concepts of open, closed, and filtered ports.
* Gained awareness of network service exposure and basic security assessment techniques.

## Conclusion

Nmap is an effective tool for discovering devices and identifying open ports within a local network. This exercise provided practical experience in network reconnaissance and helped understand how services are exposed on networked systems.
