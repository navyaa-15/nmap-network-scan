
# Local Network Port Scanning using Nmap

## Objective

The objective of this project is to learn basic network reconnaissance techniques by discovering devices connected to a local network and identifying open ports using Nmap.

## Tools Used

* Nmap 7.99
* Windows 11
* Command Prompt

## Network Information

The local system information was obtained using:

```cmd
ipconfig
```

### Screenshot

![IP Configuration](screenshots/ipconfig.png)

---

## Discovering Active Devices

The following command was used to identify active devices on the local network:

```cmd
nmap -sn 192.168.1.0/24
```

### Screenshot

![Network Scan](screenshots/network-scan.png)

### Observation

A total of 6 active devices were detected on the network, including the router and local computer.

---

## Open Port Scan

The following command was used to scan open ports on the local machine:

```cmd
nmap 192.168.1.7
```

### Screenshot

![Port Scan](screenshots/port-scan.png)

### Open Ports Found

| Port | Service      |
| ---- | ------------ |
| 135  | MSRPC        |
| 139  | NetBIOS      |
| 445  | Microsoft-DS |
| 3306 | MySQL        |
| 5357 | WSDAPI       |

---

## Understanding the Results

* **Open Ports:** Services actively listening for connections.
* **Closed Ports:** No service is using the port.
* **Filtered Ports:** Access is restricted by a firewall.

---

## Outcome

* Learned how to use Nmap for network reconnaissance.
* Identified devices connected to the local network.
* Discovered open ports and running services.
* Understood basic network service exposure concepts.

## Conclusion

This project demonstrates how Nmap can be used to identify active hosts and open ports on a local network. It provides a practical introduction to network scanning and basic cybersecurity concepts.

