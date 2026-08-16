# README: Network Scanning Using Nmap

## Project Title

Network Scanning Using Nmap

## Objective

The objective of this project is to perform a basic network scan using Nmap to discover active devices and identify open ports on a local network.

## Problem Statement

Perform a basic network scan using Nmap to discover devices connected to the local network and identify the services running on those devices.

## Tools Required

* Nmap 7.991
* Windows 11
* Command Prompt

## Implementation Steps

### Step 1: Install Nmap

Download and install Nmap on a Windows system.

### Step 2: Open Command Prompt

Open Command Prompt by pressing **Windows + R**, typing **cmd**, and pressing **Enter**.

### Step 3: Check the Nmap Installation

Run the following command:

```bash
nmap --version
```

The system displays the installed version of Nmap.

### Step 4: Find the IP Address

Run the following command:

```bash
ipconfig
```

The IPv4 address detected was **10.183.200.230**.

### Step 5: Scan the Local Network

Run the following command:

```bash
nmap 10.183.200.0/24
```

### Step 6: Analyze the Results

The scan identified two active hosts on the network.

**Host 1: 10.183.200.80**

| Port | Service      |
| ---- | ------------ |
| 53   | Domain (DNS) |

**Host 2: 10.183.200.230**

| Port | Service      |
| ---- | ------------ |
| 135  | MSRPC        |
| 139  | NetBIOS-SSN  |
| 445  | Microsoft-DS |
| 3306 | MySQL        |
| 5357 | WSDAPI       |

## Results

* Total IP addresses scanned: 256
* Active hosts found: 2
* Scan duration: 5.83 seconds

## Conclusion

The project successfully identified active devices connected to the local network. Nmap was able to detect open ports and the services running on each device. This experiment demonstrated how network scanning can be used to monitor and analyze a network environment.
